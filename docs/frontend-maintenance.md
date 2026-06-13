# 前端维护说明（Bahmni Apps）

> 写给改 Bahmni 前端、尤其是**就诊相关页面**（clinical 临床 / ADT / bedmanagement 床位 / OT 手术）的同学，以及带新人时的统一口径。
>
> 目标：说清楚 **什么时候只改主界面、什么时候要先产出另一套前端、改完最少跑什么、Docker 与 Vagrant 热部署各自怎么走、版本卡在哪里**，避免「本地能跑、打包/发布翻车」。
>
> **日常内部流程以本文件为准**；构建/发布的权威来源是 `.github/workflows/build_publish.yml`（线上就是按它跑的）。架构性细节见仓库内各 README 链接的 Confluence wiki。

---

## 0. 一句话先记住

- **`ui/`（AngularJS 主界面 / 老界面）**：**源码即所见**。热部署直接服务 `ui/app/`，改 HTML / JS / 控制器，刷新浏览器即生效，**不用构建**。
- **`micro-frontends/`（React 微前端）**：浏览器跑的是**构建产物**，不是你的 `.jsx` 源码。**只要改了 `micro-frontends/src/**`，就必须先 `yarn build`**，否则任何环境（含热部署）都看不到你的改动，发布时还会带上旧产物。

> 这条区别是「本地能跑、发布翻车」的**头号原因**：很多人开着 `ui` 的热部署/watch，改了 React 却没重建产物，本地加载的是旧 bundle 看着「正常」，发布时打进镜像的却是重新构建出来的新产物（或干脆是别人构建的旧产物），行为对不上。

---

## 1. 两套前端是什么关系（必读）

```
micro-frontends/src/**              React 源码（next-ui、ipd）
        │  cd micro-frontends && yarn build      (webpack，生产模式)
        ▼
ui/app/micro-frontends-dist/**      构建产物：shared / ipd / next-ui 的 .min.js + .min.css + i18n
        │                          （该目录被 .gitignore 忽略，clone 后为空）
        │  cd ui && yarn ci                      (grunt: bundle → uglify-and-rename → web)
        ▼
ui/dist/**                          主界面打包产物（同样被 .gitignore 忽略）
        │  package/docker/Dockerfile: COPY ui/dist/. → Apache htdocs
        ▼
bahmni/bahmni-web 镜像
```

要点：

1. micro-frontends 的 webpack 把产物**直接输出到 `ui/app/micro-frontends-dist/`**（见 `micro-frontends/webpack.config.js` 的 `output.path`）。这是两套前端唯一的耦合点。
2. 主界面在**运行时**通过各页面的 `index.html` 加载这些产物，顺序固定为 **先 `shared`，再各 mfe**。例如 `ui/app/clinical/index.html`：
   ```html
   <link rel="stylesheet" href="../micro-frontends-dist/shared.min.css"/>
   <link rel="stylesheet" href="../micro-frontends-dist/ipd.min.css"/>
   <link rel="stylesheet" href="../micro-frontends-dist/next-ui.min.css"/>
   ...
   <script src="../micro-frontends-dist/shared.min.js"></script>
   <script src="../micro-frontends-dist/ipd.min.js"></script>
   <script src="../micro-frontends-dist/next-ui.min.js"></script>
   ```
   同样的引用出现在 `clinical`、`adt`、`bedmanagement`、`ot` 等就诊相关页面。`shared` 必须最先加载（共享 React/carbon 等单例）。
3. 主界面在**构建时**也只是把 `micro-frontends-dist/*` **原样拷进 `ui/dist/`**：`ui/Gruntfile.js` 把 mfe 的 js 排除在 filerev/uglify 之外（`'!micro-frontends-dist/**/*.js'`），即 **webpack 产出什么就发什么，grunt 不会帮你重新编译 React**。

**结论**：React 改动「可见 / 可发布」的前提永远是先 `yarn build`；主界面 grunt 构建只是搬运现成产物。`ui/app/micro-frontends-dist/` 里是旧的，打出来的镜像就是旧的。

---

## 2. 决策表：只改主界面 vs 还要动另一套并先产出

| 你改了什么 | 要不要构建 micro-frontends | 步骤 |
|---|---|---|
| `ui/app/**` 的 AngularJS（控制器 / 服务 / HTML / SCSS），不涉及 React 组件 | **否** | 只走「主界面流程」；热部署刷新即可见 |
| `micro-frontends/src/**` 的 React（如 `AddAllergy`、`EditObservationForm`、`OtNotes`、`ipd/CareViewDashboard`、`ipd/IpdDashboard`） | **是** | 先 `cd micro-frontends && yarn build`，再看页面 / 再走主界面流程 |
| 两边都改 | **是** | **先** mfe `yarn build`，**再** ui 构建（顺序不能反） |
| 新增 / 重命名一个 mfe angular 模块（动了 `webpack.config.js` 的 `entry`，或新建了 `angular.module("bahmni.mfe.xxx", [])`） | **是** | 除上面外，还要在 `ui/test/__mocks__/micro-frontends.js` 加一行 mock（现有：`bahmni.mfe.ipd`、`bahmni.mfe.nextUi`），否则 `ui` 的 karma 测试起不来；并确认各 `index.html` 已引用新产物 |

---

## 3. 改完最少跑哪些测试

| 改动范围 | 最低必跑 |
|---|---|
| 只改 `ui/`（Angular） | `cd ui && yarn test`（karma / jasmine，需要本机 Chrome/Chromium）；`yarn lint` |
| 只改 `micro-frontends/`（React） | `cd micro-frontends && yarn test`（jest）；`yarn lint`（CI 用 `yarn test:ci`，带 coverage） |
| **发版前 / 跨栈改动的「防翻车」最低验证** | ① `cd micro-frontends && yarn build` 必须成功（产物刷新到 `micro-frontends-dist/`）<br>② `cd ui && yarn ci` 必须成功（= grunt `bundle` + `uglify-and-rename` + `web`，本地完整复现一次打包） |

**为什么第 ② 步不能省**：jest 过 **不等于** webpack 生产构建过，也 **不等于** 主界面 grunt 打包过。usemin / filerev / 资源引用路径这些问题只在 `yarn ci` 阶段才暴露。这一步专治「本地热部署看着好好的、CI 打包就红」。

---

## 4. 本地构建 / 发布的权威顺序

权威来源：`.github/workflows/build_publish.yml`。本地完整复现：

```bash
# 1) 先 micro-frontends
cd micro-frontends
yarn install --frozen-lock-file
yarn test:ci
yarn build                 # 产物 → ../ui/app/micro-frontends-dist/

# 2) 再主界面（等价于 ui/scripts/package.sh 的核心步骤）
cd ../ui
yarn install --frozen-lock-file
yarn ci                    # = grunt bundle && grunt uglify-and-rename && grunt web  → ui/dist/

# 3) 打镜像（CI 自动完成；本地按需）
#    package/docker/Dockerfile 会 COPY ui/dist/. 进 Apache htdocs
```

顺序固定：**micro-frontends → ui → docker，不能反。** （CI 里 ui 的打包是 `cd ui && ./scripts/package.sh`，比 `yarn ci` 多了 `--frozen-lock-file` 安装、Xvfb 跑无头浏览器、以及把 `dist/` 打成 zip，本地一般用 `yarn ci` 即可。）

---

## 5. 热部署：Docker 与 Vagrant 各自怎么走

**共同前提（再强调一遍）**：两种热部署都是把 Web 根 `/var/www/bahmniapps` **软链到 `ui/app/`（源码目录）**，所以：

- 改 **AngularJS** → 刷新浏览器即生效（不用构建）。
- 改 **React 微前端** → **仍要先 `cd micro-frontends && yarn build`**，因为浏览器加载的是 `ui/app/micro-frontends-dist/` 里的产物，不是 jsx 源码。

| | Vagrant | Docker（官方推荐） |
|---|---|---|
| 脚本 | `scripts/vagrant-link.sh [app\|dist]`（默认 `app`） | `scripts/docker-link.sh [app\|dist]`（默认 `app`） |
| 机制 | 通过 ssh 进 VM（`192.168.33.10`，私钥 `../../bahmni-vagrant/.vagrant/machines/default/virtualbox/private_key`），把 `/var/www/bahmniapps` 软链到 VM 内 `/bahmni/openmrs-module-bahmniapps/ui/app/`（外加 `style-guide`） | 在**已挂载代码的容器/主机内**执行，把 `/var/www/bahmniapps` 软链到 `/bahmni-code/openmrs-module-bahmniapps/ui/app/` |
| 前提 | `bahmni-vagrant` 仓与本仓**平级**存在，且 VM 已 `vagrant up` | 代码已挂进容器；详见 wiki《Bahmni-Web Configurations docker》 |
| 想发「构建后」产物 | `scripts/vagrant-link.sh dist`（软链到 `ui/dist/`，需先 `yarn ci`） | `scripts/docker-link.sh dist`（同理） |

**一句话区分**：Vagrant 走 **ssh + VM 路径**（`vagrant-link.sh`），Docker 走**容器内挂载路径**（`docker-link.sh`）；机制都是软链 `app/`，区别只在「在哪执行、代码挂在哪个路径」。无论哪种，**改了 React 都要先 `yarn build`**。

---

## 6. 版本与依赖卡在哪里（必读）

| 项 | 现状 / 卡点 |
|---|---|
| **Node** | CI 两套都用 **14.x**。⚠️ 仓库 `.nvmrc` 与旧 README 曾写 `10.11.0`，**已过时**：micro-frontends 工具链（webpack 5 / jest 29 / sass 1.63 / babel 7.22）在 Node 10 **根本跑不起来**。**统一用 Node 14.x**（本次已把 `.nvmrc` 与 README 更正为 14）。 |
| **包管理器** | **必须用 yarn**。两个 `package.json` 的 `preinstall` / `engines` 会拒绝 npm。安装统一加 `--frozen-lock-file`（与 CI 一致），不要随手改动 lock 文件。 |
| **Ruby / compass（仅 ui）** | 主界面 SCSS 由 `grunt-contrib-compass` 编译，需要 **Ruby 3.1 + `gem install compass`**。micro-frontends 用 dart-sass，不需要 compass。 |
| **bower（仅 ui）** | 主界面仍依赖 `@bower_components/*`（AngularJS 1.4.9 等），CI 里 `npm install -g bower`；`ui` 的 `postinstall` 会把 `node_modules/@bower_components` 软链成 `app/components`。这是主界面卡在老 Angular 的根因之一，升级牵一发动全身。 |
| **React / carbon（mfe）** | 钉死 **React 16.14.0**、carbon-components 10.x。webpack Module Federation 里 `react` / `react-dom` / `carbon-components(-react)` / `bahmni-carbon-ui` 都是 `singleton + eager`。升级这些要**同时**改 `webpack.config.js` 的 `shared` 配置与各 `index.html` 的加载顺序，否则运行时报「多实例 / 版本不符」。 |
| **构建产物不进 git** | `ui/app/micro-frontends-dist`、`ui/dist`、`ui/app/components` 都在 `.gitignore`。**全新 clone 后这些目录是空的**，所以 MFE 区域会空白/报错 → 先按第 4 节构建一遍。 |

---

## 7. 「表面成功、实际不可发布」自查清单

- [ ] 改了 `micro-frontends/src/**`，但**没跑 `yarn build`** → 本地仍是旧产物，发布带旧/错产物。
- [ ] 用了 **npm** 装依赖 → `preinstall` 报错或 lock 漂移。
- [ ] 按旧 README/`.nvmrc` 用了 **Node 10** → micro-frontends 构建直接失败。
- [ ] 新增 mfe 模块**忘了**在 `ui/test/__mocks__/micro-frontends.js` 注册 → `ui` 测试挂。
- [ ] 只在热部署 `ui/app` 看着「好了」，但**没跑 `cd ui && yarn ci`** → grunt 打包阶段才暴露的引用/路径问题没被发现。
- [ ] 全新 clone 后页面空白 → 产物被 gitignore，未构建。

---

## 8. 本仓已知过时 / 待清理（附录，便于后续收口）

- 根 `README.md` 的 **Travis 徽章** 与仓内 `.travis.yml`：发布实际走 **GitHub Actions**（`build_publish.yml`），Travis 已无效。
- `ui/package.json` 的 `bugs.url` 写成了 `https://github.com/Bhamni/opd/issues`（拼写错误，应为 `Bahmni/openmrs-module-bahmniapps`）。
- 仓库内多个 README 仍指向 Confluence wiki 作为架构出处；**日常内部流程以本文件为准**，如与 wiki 冲突，按本文件执行并提 issue 收口。

---

> 最后更新：2026-06-14。若改动了构建 / 部署相关逻辑，请同步更新本文件与 `.github/workflows/build_publish.yml` 对应步骤，避免文档再次与实际流程漂移。
