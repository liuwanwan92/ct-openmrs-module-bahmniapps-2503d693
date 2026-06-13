# 前端维护手册

> 本文档是 `openmrs-module-bahmniapps` 前端日常开发与发布的统一口径。
> 所有涉及前端改动的 PR 都应对照本文档自查，避免"本地能跑、CI 翻车"。
> 如有疑问或发现过时内容，请直接更新本文档或提 Issue。

---

## 目录

1. [架构速览：两套前端是什么关系](#1-架构速览两套前端是什么关系)
2. [什么时候只改主界面、什么时候还要动 micro-frontends](#2-什么时候只改主界面什么时候还要动-micro-frontends)
3. [环境与版本锁定](#3-环境与版本锁定)
4. [一次性环境安装](#4-一次性环境安装)
5. [构建命令与最小验证清单](#5-构建命令与最小验证清单)
6. [测试：改完最少该跑哪些](#6-测试改完最少该跑哪些)
7. [热部署：Docker 与 Vagrant 各自怎么走](#7-热部署docker-与-vagrant-各自怎么走)
8. [CI 流水线：PR 校验与正式发布](#8-ci-流水线pr-校验与正式发布)
9. [新增 MFE 模块时的必做清单](#9-新增-mfe-模块时的必做清单)
10. [常见翻车场景与排查](#10-常见翻车场景与排查)
11. [分散文档索引](#11-分散文档索引)

---

## 1. 架构速览：两套前端是什么关系

```
┌─────────────────────────────────────────────────────────────┐
│  micro-frontends/  (React 16 + Webpack 5 + Module Federation)│
│                                                             │
│  yarn install → yarn build                                  │
│  产物输出到: ../ui/app/micro-frontends-dist/                 │
│    ├── shared.min.js / shared.min.css   (共享层，必须最先加载)│
│    ├── next-ui.min.js / next-ui.min.css (本地 React 组件)    │
│    ├── ipd.min.js / ipd.min.css         (远程 IPD 模块)      │
│    └── i18n/                            (翻译文件)           │
└──────────────────────────┬──────────────────────────────────┘
                           │ 产物被 Grunt 当作"库文件"直接消费
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  ui/  (AngularJS 1.4.9 + Grunt + Compass/SASS)              │
│                                                             │
│  yarn install → yarn ci                                     │
│  最终产物: ui/dist/  → 部署到 Apache / Docker / K8s          │
│  包含 11 个业务模块:                                         │
│    patients, clinical, adt, orders, bedmanagement, home,     │
│    admin, registration, ot, document-upload, reports         │
└─────────────────────────────────────────────────────────────┘
```

**关键依赖关系：** `ui/` 的 Grunt 构建在 `copy:dist` 阶段会把
`micro-frontends-dist/` 下的 `.min.js` 和 `.min.css` 文件直接打包进最终产物。
如果这些文件不存在（即你没有先执行 micro-frontends 的构建），Grunt 不会报错——
但打出来的包在浏览器里会报 `404` 或 Angular 模块缺失错误。

---

## 2. 什么时候只改主界面、什么时候还要动 micro-frontends

### 只改 `ui/` 的场景（不需要重新构建 micro-frontends）

| 改动范围 | 示例 |
|---------|------|
| 修改 `ui/app/` 下任意 AngularJS 控制器、服务、指令、模板 | 修改就诊页面的某个 controller |
| 修改 `ui/app/styles/` 下的 SCSS 文件 | 调整某个模块的样式 |
| 修改 `ui/app/i18n/` 下的翻译 JSON | 修改某个按钮的中英文文案 |
| 修改 `ui/app/` 下的 HTML 模板 | 调整 registration 页面布局 |
| 修改 `ui/app/lib/` 下的 vendored 库 | 升级某个第三方库的本地副本 |

### 必须同时构建 `micro-frontends/` 的场景

| 改动范围 | 示例 |
|---------|------|
| 修改 `micro-frontends/src/` 下任意 React 组件 | 修改患者过敏组件、OT Notes |
| 新增或修改 `micro-frontends/src/next-ui/` 下的组件 | 添加新的 Next-UI 组件 |
| 修改 `micro-frontends/webpack.config.js` | 调整 Module Federation 配置 |
| 修改 `micro-frontends/public/i18n/` 下的翻译文件 | 修改 MFE 层的翻译文案 |
| 升级 `micro-frontends/package.json` 中的依赖 | 升级 carbon-components-react |
| 修改 `micro-frontends/src/shared.js` | 修改共享 polyfill 或 Carbon 样式引入 |

### 两边都要改的场景

| 场景 | 说明 |
|------|------|
| React 组件接口变更，AngularJS 侧需要传不同参数 | MFE 改组件 + ui 改调用方 |
| 新增一个 MFE 模块 | MFE 加 entry + ui 加 Angular 模块声明和 HTML 引用 |
| 共享翻译 key 变更 | 两边 i18n 文件同步更新 |

> **判断口诀：** 改了 `micro-frontends/` 目录下的任何文件 → 必须先 `yarn build`，
> 再进 `ui/` 执行构建。只改 `ui/` 下的文件 → 直接构建 `ui/` 即可。

---

## 3. 环境与版本锁定

### 版本对照表（以 CI 为准）

| 工具 | 本地推荐版本 | CI 实际使用版本 | 说明 |
|------|------------|---------------|------|
| **Node.js** | **14.x** | **14.x** | `.nvmrc` 中写的 `v10.11.0` **已过时**，CI 实际用 14.x。本地请用 14.x |
| **Ruby** | 3.1 | 3.1 | 用于 Compass (SASS 编译器)，推荐用 rvm 管理 |
| **Yarn** | 最新稳定版 | 最新稳定版 | 两个子项目都强制使用 Yarn，**禁止使用 npm** |
| **Grunt CLI** | 最新 | 最新 | `npm install -g grunt-cli` |
| **Compass** | 最新 | 最新 | `gem install compass`（Ruby gem） |
| **Bower** | 最新 | 最新 | CI 安装了 bower，但本项目已通过 Yarn + `@bower_components` 管理依赖 |

> ⚠️ **`.nvmrc` 与 CI 不一致**
>
> `.nvmrc` 文件中写的是 `v10.11.0`，但 GitHub Actions CI（`validate_pr.yml` 和
> `build_publish.yml`）使用的是 **Node 14.x**。README 中也写的是 10.11.0。
> 这是历史遗留问题。**实际应以 CI 的 14.x 为准**。
>
> 建议：本地使用 `nvm install 14 && nvm use 14`。如果团队确认可以统一，
> 应将 `.nvmrc` 更新为 `14`。

### 包管理器：Yarn，不是 npm

两个子项目的 `package.json` 都有对应 `yarn.lock`，且 `ui/package.json` 的
`preinstall` 脚本会主动拒绝 npm。**统一使用 yarn**，不要尝试 `npm install`。

### 操作系统

- CI 运行在 `ubuntu-latest`（GitHub Actions runner）
- 本地开发推荐 macOS 或 Linux
- Windows 用户建议使用 WSL2

---

## 4. 一次性环境安装

```bash
# 1. Node.js (推荐用 nvm)
nvm install 14
nvm use 14
node -v  # 应显示 v14.x.x

# 2. Yarn
npm install -g yarn

# 3. Grunt CLI
npm install -g grunt-cli

# 4. Ruby 3.1 (推荐用 rvm)
rvm install 3.1
rvm use 3.1
ruby -v  # 应显示 ruby 3.1.x

# 5. Compass (SASS 编译器)
gem install compass

# 6. 验证
compass --version
grunt --version
yarn --version
```

---

## 5. 构建命令与最小验证清单

### 完整构建（首次拉代码 / 切分支 / 不确定时）

```bash
# 第一步：构建 micro-frontends（约 1-2 分钟）
cd micro-frontends
yarn install
yarn build
# 产物在 ../ui/app/micro-frontends-dist/

# 第二步：构建主界面（约 3-5 分钟）
cd ../ui
yarn install
yarn ci
# 产物在 dist/
```

`yarn ci` 内部依次执行：
1. `grunt bundle`（eslint → copy → clean → compass → usemin → ngAnnotate → concat → preprocess → imagemin → htmlmin → cssmin → copy → filerev → usemin）
2. `grunt uglify-and-rename`（压缩 JS 并按模块目录重命名）
3. `grunt web`（运行 Karma 测试 + HTML 预处理为 online 模式）

### 日常快速构建（只改了 ui/ 下的代码）

```bash
cd ui

# 如果只改了 JS/HTML，不需要重新编译 SASS：
yarn bundle          # 完整构建但不跑测试
# 或
yarn ci              # 完整构建 + 跑测试（推荐）

# 如果只改了 SCSS：
yarn compass         # 只编译 SASS → CSS
# 或
yarn watch           # 持续监听 SCSS 变更并自动编译（开发时用）
```

### 日常快速构建（只改了 micro-frontends/ 下的代码）

```bash
cd micro-frontends
yarn build           # Webpack production 构建
# 或
yarn build:dev       # Webpack development 构建（不压缩，方便调试）

# 然后必须重新构建 ui/ 才能把新产物打进 dist/
cd ../ui
yarn ci              # 或至少 yarn bundle
```

> **注意：** `yarn build:dev` 生成的产物也能被 Grunt 消费，但发布时必须用
> `yarn build`（production 模式）。

---

## 6. 测试：改完最少该跑哪些

### 最小测试清单

| 你改了什么 | 至少跑这些 | 命令 |
|-----------|-----------|------|
| 只改了 `ui/` 下的 AngularJS 代码 | Karma 单元测试 | `cd ui && yarn test` |
| 只改了 `micro-frontends/` 下的 React 组件 | Jest 单元测试 | `cd micro-frontends && yarn test` |
| 两边都改了 | 两边测试都跑 | 分别执行上述命令 |
| 不确定 / 准备提 PR | **跑完整 CI 流程** | `cd micro-frontends && yarn test:ci` + `cd ui && yarn ci` |

### 详细测试命令

#### micro-frontends/ (Jest)

```bash
cd micro-frontends

yarn test            # 跑一次所有测试
yarn test:ci         # CI 模式 + 覆盖率（PR 校验用这个）
yarn test --watch    # 持续监听模式（开发时用）
yarn test -- -t "AllergyComponent"  # 只跑名字匹配的测试
yarn lint            # ESLint 检查
```

#### ui/ (Karma + Jasmine)

```bash
cd ui

yarn test            # 跑一次 Karma 测试（Firefox）
yarn test:watch      # 持续监听模式
yarn web             # Karma 测试 + HTML 预处理（CI 用这个）
yarn lint            # ESLint 检查
yarn lint:fix        # ESLint 自动修复
yarn coverage        # 查看覆盖率报告
```

### 覆盖率门槛

CI 会检查覆盖率，低于以下阈值会失败：

| 指标 | 最低要求 |
|------|---------|
| Statements | 70% |
| Branches | 59% |
| Functions | 62.5% |
| Lines | 70% |

### 关于 Karma 测试浏览器

Karma 配置使用 **Firefox** 运行测试。在 CI 中通过 Xvfb（虚拟帧缓冲）实现
无头运行。本地如果 Firefox 不可用，测试会失败——请确保已安装 Firefox。

---

## 7. 热部署：Docker 与 Vagrant 各自怎么走

### Docker 热部署

适用于使用 Bahmni Docker 部署方案的开发环境。

**原理：** 在 Docker 容器内创建符号链接，将 `/var/www/bahmniapps` 指向
你本地代码目录，这样修改 `ui/app/` 下的文件后刷新浏览器即可看到效果。

```bash
# 在 Docker 容器内执行（或通过 docker exec 执行）：
scripts/docker-link.sh

# 或指定链接 dist 目录（用于测试构建产物）：
scripts/docker-link.sh dist
```

**docker-link.sh 做了什么：**
- 删除 `/var/www/bahmniapps`
- 创建符号链接：`/var/www/bahmniapps` → `/bahmni-code/openmrs-module-bahmniapps/ui/app/`
  （或 `ui/dist/`，取决于参数）

**Docker 热部署的注意事项：**
- 链接到 `ui/app/`（源码目录）：JS/HTML 改动实时生效，**SCSS 改动需先 `yarn compass` 编译**
- 链接到 `ui/dist/`（构建产物）：需要每次改动后重新执行 `yarn ci`
- Docker 容器内的代码路径是 `/bahmni-code/`，需要确保 volume mount 正确

**详细配置参考：**
[Bahmni Web Configurations Docker (Wiki)](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/3117449349/Bahmni-Web+Configurations+docker)

### Vagrant 热部署

适用于使用 Bahmni Vagrant 虚拟机的开发环境。

**原理：** 通过 SSH 在 Vagrant VM 内创建符号链接。

```bash
# 在宿主机执行：
scripts/vagrant-link.sh

# 或指定链接 dist 目录：
scripts/vagrant-link.sh dist
```

**vagrant-link.sh 做了什么：**
- 通过 SSH 连接到 Vagrant 箱（`192.168.33.10`，使用 VirtualBox 私钥）
- 删除 `/var/www/bahmniapps`
- 创建符号链接：`/var/www/bahmniapps` → `/bahmni/openmrs-module-bahmniapps/ui/app/`
- 同时链接 style-guide：`/var/www/style-guide` → `ui/style-guide/`

**Vagrant 的前提条件：**
- Vagrant VM 已启动（`vagrant up`）
- 代码已同步到 VM 内的 `/bahmni/` 目录（通常通过 synced folder）
- SSH 密钥路径正确（脚本自动查找 `../../bahmni-vagrant/.vagrant/` 下的私钥）

### 热部署对比

| 特性 | Docker | Vagrant |
|------|--------|---------|
| 符号链接目标路径 | `/bahmni-code/openmrs-module-bahmniapps/ui/app/` | `/bahmni/openmrs-module-bahmniapps/ui/app/` |
| 执行方式 | 在容器内执行脚本 | 在宿主机通过 SSH 执行 |
| JS 改动实时生效 | ✅ | ✅ |
| SCSS 改动 | 需先 `yarn compass` | 需先 `yarn compass` |
| micro-frontends 改动 | 需先 `yarn build` + 重新 Grunt | 需先 `yarn build` + 重新 Grunt |
| 推荐使用场景 | 新环境，推荐方案 | 老环境，遗留方案 |

> ⚠️ **热部署链接到 `ui/app/`（源码）时：**
> - AngularJS 的 JS/HTML 改动可以直接刷新看到
> - **但 SASS 必须先编译**（`yarn compass` 或 `yarn watch`），否则浏览器加载的是旧 CSS
> - **micro-frontends 的改动必须重新走完整构建链**（MFE `yarn build` → ui `yarn bundle`）
>   因为 MFE 产物是预编译的 `.min.js/.min.css` 文件，不是源码

---

## 8. CI 流水线：PR 校验与正式发布

### PR 校验（validate_pr.yml）

每次提交 PR 到 `master` 分支时自动触发。执行的步骤与生产构建完全一致：

```
1. 安装 Node 14.x + Ruby 3.1
2. 安装全局工具：bower, grunt-cli, compass, yarn
3. cd micro-frontends && yarn install --frozen-lock-file
4. cd micro-frontends && yarn test:ci          ← Jest 测试 + 覆盖率
5. cd micro-frontends && yarn build            ← Webpack 构建
6. cd ui && yarn cache clean && ./scripts/package.sh
   ├── yarn install --frozen-lock-file
   ├── yarn bundle                             ← Grunt 完整构建
   ├── yarn uglify-and-rename                  ← JS 压缩
   ├── Xvfb + yarn web                         ← Karma 测试
   └── zip dist/ → target/bahmniapps.zip
```

**如果 PR 校验失败，最常见的几个原因：**
1. ESLint 报错 → `cd ui && yarn lint` 本地复现
2. micro-frontends Jest 测试失败 → `cd micro-frontends && yarn test` 本地复现
3. Karma 测试失败 → `cd ui && yarn test` 本地复现
4. 覆盖率不达标 → `cd ui && yarn coverage` 查看报告
5. `yarn.lock` 与 `package.json` 不一致 → 确保用 `yarn install` 而非手动改

### 正式发布（build_publish.yml）

触发条件：推送到 `master` 或 `release-*` 分支、打语义化版本 tag、翻译同步完成。

在 PR 校验基础上额外执行：
1. 推送翻译到 Transifex
2. Docker 构建 & 推送到 Docker Hub（`bahmni/bahmni-web`，支持 amd64 + arm64）
3. Helm Chart 打包 & 发布到 `Bahmni/helm-charts` 仓库

### 本地模拟 CI（提交前自查）

```bash
# 完整模拟 CI 流程：

# 1. micro-frontends
cd micro-frontends
yarn install --frozen-lock-file
yarn test:ci
yarn build

# 2. ui
cd ../ui
yarn cache clean
yarn install --frozen-lock-file
yarn bundle
yarn uglify-and-rename
yarn web    # 需要 Firefox + Xvfb (Linux)
```

---

## 9. 新增 MFE 模块时的必做清单

当你需要在 `micro-frontends/` 中新增一个模块时，以下步骤缺一不可：

1. **在 `micro-frontends/src/` 下创建模块目录和入口文件**

2. **修改 `micro-frontends/webpack.config.js`**
   - 在 `entry` 中添加新入口
   - 如有远程模块，在 `ModuleFederationPlugin` 的 `remotes` 中注册

3. **构建并验证产物**
   ```bash
   cd micro-frontends && yarn build
   # 确认 ../ui/app/micro-frontends-dist/ 下有新模块的 .min.js 和 .min.css
   ```

4. **修改 `ui/Gruntfile.js`**
   - 在 `libraryJSFiles` 数组中添加 `micro-frontends-dist/<新模块>.min.js`
   - 在 `libraryCSSFiles` 数组中添加 `micro-frontends-dist/<新模块>.min.css`

5. **在 `ui/test/__mocks__/micro-frontends.js` 中添加 mock**
   ```javascript
   // 每个 MFE Angular 模块都需要一个空 mock
   angular.module("bahmni.mfe.<新模块名>", []);
   ```
   > 不加 mock → Karma 测试会报 Angular 模块找不到，整个测试套件失败

6. **在对应的 `ui/app/<module>/index.html` 中引用新模块**
   - 添加 `<script>` 标签引用 MFE 的 JS
   - 添加 `<link>` 标签引用 MFE 的 CSS

7. **如有翻译需求，在 `micro-frontends/public/i18n/` 下添加翻译文件**

8. **更新 `micro-frontends/README.md` 中的模块列表**

---

## 10. 常见翻车场景与排查

### 场景 1：本地能跑，提 PR 后 CI 构建失败

**最常见原因：** 没有先构建 micro-frontends

- CI 会先 `yarn build` micro-frontends，再构建 ui
- 如果你本地只跑了 `cd ui && yarn ci`，但 `micro-frontends-dist/` 不存在或过时
- 本地可能不报错（因为旧的产物文件还在），但 CI 从干净状态开始就会找不到文件

**排查：**
```bash
# 清理所有产物，从干净状态构建
rm -rf ui/app/micro-frontends-dist
rm -rf ui/dist
cd micro-frontends && yarn install && yarn build
cd ../ui && yarn install && yarn ci
```

### 场景 2：改了 React 组件，但页面上没变化

**原因：** MFE 产物是预编译的，热部署链接的是 `ui/app/` 源码目录。

**解决：**
```bash
cd micro-frontends && yarn build    # 重新编译 React 组件
cd ../ui && yarn bundle             # 让 Grunt 把新产物拷进 dist/
# 如果热部署链接的是 ui/app/，则还需要确保 micro-frontends-dist/ 下的文件是最新的
```

### 场景 3：SCSS 改了但样式没变

**原因：** SCSS 需要 Compass 编译成 CSS，热部署不会自动编译。

**解决：**
```bash
cd ui
yarn compass     # 编译一次
# 或
yarn watch       # 持续监听（开发推荐）
```

### 场景 4：`yarn install` 报 node 版本不对

**原因：** 使用了 `.nvmrc` 中的 v10.11.0（已过时），某些依赖需要更高版本。

**解决：**
```bash
nvm install 14
nvm use 14
```

### 场景 5：Karma 测试启动失败，浏览器找不到

**原因：** Karma 配置使用 Firefox，本地可能没装或没在 CI 环境中配置 Xvfb。

**解决：**
```bash
# macOS：安装 Firefox
brew install --cask firefox

# Linux CI 环境：需要 Xvfb
Xvfb :99 &
export DISPLAY=:99
yarn test
```

### 场景 6：`npm install` 报错

**原因：** 项目强制使用 Yarn，`ui/package.json` 的 `preinstall` 钩子会拒绝 npm。

**解决：** 用 `yarn install` 代替 `npm install`。

### 场景 7：`yarn install` 报 `yarn.lock` 冲突

**原因：** 手动修改了 `package.json` 的依赖版本但没重新 `yarn install`。

**解决：**
```bash
yarn install                    # 重新生成 yarn.lock
# 提交时确保 yarn.lock 一并提交
```

### 场景 8：CI 报覆盖率不达标

**原因：** 新增代码没有写测试，或删了大量测试但没补充新的。

**解决：**
```bash
cd ui && yarn coverage           # 查看详细覆盖率报告
cd micro-frontends && yarn test:ci  # 查看 MFE 覆盖率
```

---

## 11. 分散文档索引

以下是项目中所有与前端相关的文档和资源位置，统一索引：

| 位置 | 内容 | 备注 |
|------|------|------|
| `README.md`（根目录） | 项目总览、构建步骤、热部署简介 | 本文档为其补充 |
| `micro-frontends/README.md` | MFE 架构说明、构建命令、产物说明 | Wiki 链接见下 |
| `ui/package.json` | 主界面所有构建脚本和依赖 | `scripts` 字段 |
| `micro-frontends/package.json` | MFE 构建脚本和依赖 | `scripts` 字段 |
| `ui/Gruntfile.js` | Grunt 构建流水线完整定义 | 634 行，核心配置 |
| `micro-frontends/webpack.config.js` | Webpack + Module Federation 配置 | 含详细 JSDoc |
| `ui/scripts/package.sh` | CI 打包脚本（bundle + test + zip） | 被 GitHub Actions 调用 |
| `scripts/docker-link.sh` | Docker 热部署符号链接脚本 | |
| `scripts/vagrant-link.sh` | Vagrant 热部署符号链接脚本 | |
| `scripts/vagrant_functions.sh` | Vagrant SSH 工具函数 | |
| `ui/test/config/karma.conf.js` | Karma 测试配置（浏览器、覆盖率等） | |
| `micro-frontends/jest.config.js` | Jest 测试配置 | |
| `ui/test/__mocks__/micro-frontends.js` | MFE Angular 模块 mock | **新增 MFE 必改** |
| `.github/workflows/validate_pr.yml` | PR 校验流水线 | |
| `.github/workflows/build_publish.yml` | 正式发布流水线 | |
| `.github/workflows/pull_translations.yml` | 翻译同步（每月 1 号） | |
| `.eslintrc`（根目录） | AngularJS ESLint 规则 | |
| `micro-frontends/.eslintrc.js` | React ESLint 规则 | |
| `package/docker/Dockerfile` | Docker 镜像构建（Apache + 静态文件） | |
| `package/helm/` | Kubernetes Helm Chart | |

### 外部 Wiki 链接

- [Bahmni MFE 架构](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/3210477602/Micro-frontends+MFE+architecture+for+UI)
- [如何添加/编辑/集成 MFE](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/3211755555/How+to+implement+micro-frontends)
- [Bahmni Web Docker 配置](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/3117449349/Bahmni-Web+Configurations+docker)
- [调试 AngularJS](https://www.newline.co/ng-book/p/Debugging-AngularJS/)
- [AngularJS 60 分钟入门视频](http://www.youtube.com/watch?v=i9MHigUZKEM)
- [Bahmni EMR 百万行代码博客](https://medium.com/bahmni-blog/bahmni-emr-1million-lines-of-open-source-code-87e610e9a4ec)
- [JIRA: Volunteer Board](https://bahmni.atlassian.net/secure/RapidBoard.jspa?rapidView=25&projectKey=BAH&quickFilter=66)

---

> **最后更新：2026-06-14**
> 如发现本文档与实际代码/CI 不一致，请优先以代码和 CI 配置为准，并更新本文档。
