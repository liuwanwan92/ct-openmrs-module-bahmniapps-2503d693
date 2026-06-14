# Registration 模块前端开发指南

> 面向接手「病人注册 / 编辑资料」的前端开发。目标不是罗列目录，而是让你在动手前能判断：
> **「我这个改动会波及哪些文件、哪些是新建/编辑不一致的坑、要补哪些单测」**。
>
> 路径约定：除特别说明外，下文文件路径均相对于 `ui/app/registration/`，单测相对于 `ui/test/unit/registration/`。
> 技术栈：AngularJS 1.x + `ui.router`。模块名 `registration`（壳）/ `bahmni.registration`（业务，绝大多数文件挂在这里）。

---

## 0. 先看这张「牵一发动全身」的关系图

```
                       initialization()  ──(每个主路由 resolve 时跑一次)
                              │  写入 $rootScope.patientConfiguration / addressLevels /
                              │       genderMap / relationshipTypes / fieldValidation ...
                              ▼
        ┌───────────────────────────── 几乎所有下游都读它 ─────────────────────────────┐
        ▼                         ▼                      ▼                  ▼            ▼
 CreatePatientController   EditPatientController   mappers(create/update/openmrs)  identifiers  directives
        │ $scope.patient=patient.create()   │ $scope.patient=openmrsPatientMapper.map(server)
        │ $scope.createPatient=true         │ (不设 createPatient ⇒ 视为编辑)
        ▼                                    ▼
   newpatient.html                      editpatient.html
        │  ng-include 'views/patientcommon.html'  ←—— 同一个共享子视图，两边都用
        ▼                                    ▼
   <div ng-controller="PatientCommonController">   ← 子作用域，靠原型继承拿到上面的 $scope.patient
        │  内部再挂：address-fields / top-down-address-fields、extra-patient-identifiers、
        │            attribute-types、patient-relationship、age/dob、death-info
        ▼
   <patient-action>  ← 渲染「保存 / 开就诊 / 进就诊详情」按钮；
                       它往 $scope.actions 上挂 followUpAction()，由上面的控制器在保存成功后回调
```

**一句话心智模型**：
`initialization()` 把配置放到 `$rootScope` → 新建/编辑控制器各自构造 `$scope.patient` → 两个页面都 `ng-include` 同一个 `patientcommon.html`（挂 `PatientCommonController`）→ 公共视图里的指令通过**作用域继承**直接读写父级的 `$scope.patient`。
所以「改一个字段」往往同时牵动：**模型构造、两个 mapper、公共视图/指令、以及对应单测**。这正是漏改的根因。

---

## 1. 页面入口与路由

路由定义在 `app.js`（`$stateProvider`，约 33–93 行）。默认路由 `otherwise('/search')`。

| State | URL | 控制器 | 内容视图 | 说明 |
|---|---|---|---|---|
| `search` | `/search` | `SearchPatientController` | `views/search.html` | 默认页，搜索 + 进入新建/编辑 |
| `newpatient` | `/patient/new` | `CreatePatientController` | `views/newpatient.html` | 新建 |
| `patient` | `/patient/:patientUuid` | —（abstract） | — | 抽象父 state，挂 `initialize` resolve |
| `patient.edit` | `?serverError` | `EditPatientController` | `views/editpatient.html` | 编辑（含 `print-options` 头部扩展） |
| `patient.visit` | `/patient/:patientUuid/visit` | `VisitController` | `views/visit.html` | 就诊信息（观察/encounter，非人口学保存） |
| `patient.printSticker` | `/printSticker` | — | `views/notimplemented.html` | 占位 |

- 每个主 state 的 `resolve.initialize` 都会调用 `initialization()`（见 `initialization.js`）。**任何依赖 `$rootScope.patientConfiguration` 等配置的改动，源头都在这里**。
- **隐藏副作用（审计日志）**：`app.js` 的 `.run()`（约 98–129 行）监听 `$stateChangeSuccess`。`newpatient → patient.edit/visit` 会额外记 `newpatient.save`；进入 `patient.edit` 记 `patient.view`。改路由跳转/状态名时，留意 `Bahmni.Registration.StateNameEvenTypeMap` 与 `getStates()`。

---

## 2. 一次「保存」的完整链路（务必对照看新建 vs 编辑）

### 2.1 新建（Create）

```
form(single-submit="create()")            // newpatient.html:3  —— 防重复提交在这里
  └─ CreatePatientController.create()      // createPatientController.js:206
       1) addNewRelationships()            //   仅取 newlyAddedRelationships（不含删除）
       2) ValidationUtil.validate(patient, patientConfiguration.attributeTypes)  // 校验失败→showMessage 并 return $q.when({})
       3) spinner.forPromise(createPromise())
            └─ createPatient()             // createPatientController.js:172
                 └─ patientService.create(patient, jumpAccepted)         // services/patientService.js:72
                      └─ patientServiceStrategy.create(...)              // services/defaultPatientServiceStrategy.js:48
                           ├─ new CreatePatientRequestMapper(moment()).mapFromPatient(attributeTypes, patient)
                           └─ POST  {baseOpenMRSRESTURL}/bahmnicore/patientprofile   header: Jump-Accepted
                 成功 → copyPatientProfileDataToScope() → $scope.actions.followUpAction(data)  // 由 <patient-action> 提供
                 失败 412 → 弹 customIdentifierConfirmation（号段跳跃确认）→ 接受后 createPatient(true) 重试
                 失败 isIdentifierDuplicate → 记 errorMessage，链路结束后 showMessage
  保存后 afterSave()                        // createPatientController.js:223 → $state.go('patient.edit')
```

### 2.2 编辑（Edit）

```
进入页面立即并行拉取                          // editPatientController.js:61-80
  ├─ patientService.get(uuid) → openmrsPatientMapper.map() → $scope.patient   // 把服务端 patient 映射成 app 模型
  │     同时保存原始 $scope.openMRSPatient（update 时要用它做属性/标识符合并）
  ├─ encounterService.getDigitized(uuid)  → $scope.isDigitized
  └─ patientService.getAllPatientIdentifiers(uuid) → $rootScope.patientIdentifiers

form(single-submit="update()")            // editpatient.html:3
  └─ EditPatientController.update()         // editPatientController.js:82
       1) addNewRelationships()            //   newlyAddedRelationships ＋ deletedRelationships（含作废）  ←★与新建不同
       2) ValidationUtil.validate(...)     //   同一套校验
       3) patientService.update(patient, openMRSPatient)                 // services/patientService.js:76（额外传 attributeTypes）
            └─ patientServiceStrategy.update(...)                        // services/defaultPatientServiceStrategy.js:57
                 ├─ new UpdatePatientRequestMapper(moment()).mapFromPatient(attributeTypes, openMRSPatient, patient)
                 └─ POST {baseOpenMRSRESTURL}/bahmnicore/patientprofile/{uuid}
       成功 → if(!data.error) successCallBack(data) 重新映射 + followUpAction(data)
  保存后 afterSave()                        // editPatientController.js:125 → 仅 showMessage（停留本页）
```

> ★ **关键不对称（最容易踩）**：
> `defaultPatientServiceStrategy.update()`（57–71 行）在**失败时也 `deferred.resolve(reason)`**，即 **update 永不 reject**，靠返回体里的 `.error` 判断成败 —— 所以 `EditPatientController.update()` 用 `if (!patientProfileData.error)`。
> 而 `create()`（48–55 行）返回**原始 `$http` promise**，会 reject —— 所以 412/重复号才能在控制器里被 `catch` 到。
> **改保存错误处理时，新建和编辑要分别处理，不能照搬。**

---

## 3. 分层职责速查（改之前先定位「该改哪一层」）

| 层 | 文件 | 负责什么 | 不负责什么 |
|---|---|---|---|
| 路由/壳 | `app.js`, `init.js` | state、resolve、审计日志副作用 | 业务逻辑 |
| 初始化 | `initialization.js` | 拉取并写入 `$rootScope` 全部配置 | 单条记录的增改 |
| 控制器（页面级） | `controllers/createPatientController.js` / `editPatientController.js` / `visitController.js` / `searchPatientController.js` | 组织本页 `$scope.patient`、提交动作、成功/失败编排 | 字段渲染、请求体结构 |
| 控制器（共享） | `controllers/patientCommonController.js` | 两页共用：姓名/性别/死亡信息、显隐规则、未保存确认弹窗、外部身份源弹窗、自动补全 | 决定走 create 还是 update |
| Service（门面） | `services/patientService.js` | 对外 API：`create/update/get/search/getAllPatientIdentifiers/updateImage...` | 真正的 HTTP & mapper（转交 strategy） |
| Service（策略/实现） | `services/defaultPatientServiceStrategy.js`（注册名 `patientServiceStrategy`） | **真正调 mapper + 发 HTTP**、号段生成、失败语义 | UI |
| Mapper | `mappers/createPatientRequestMapper.js` / `updatePatientRequestMapper.js` / `openmrsPatientMapper.js` | app 模型 ⇄ 服务端结构 | 校验、发请求 |
| Model | `models/patient.js` / `identifier.js` / `identifiers.js` / `patientConfig.js` / `age` | 内存数据结构与小逻辑（算年龄、标识符生成/作废） | 持久化 |
| 指令 | `directives/addressFields.js` / `topDownAddressFields.js` / `extraPatientIdentifiers.js` / `patientRelationship.js` / `patientAction.js` / `printOptions.js` | 局部 UI + 直接读写父级 `$scope.patient` 子树 | 顶层保存编排 |
| 视图 | `views/*.html` | 模板与指令编排 | — |

校验入口：`Bahmni.Common.Util.ValidationUtil.validate(patient, attributeTypes)`，**新建和编辑都调用同一个**（见 2.1/2.2）。差异不在这里，而在「标识符」「关系」「属性合并」上（见 §5）。

---

## 4. 共享状态契约（跨页面/跨指令的「隐形接口」——最重要的一节）

`PatientCommonController` 和公共视图里的指令**不自己造数据**，而是靠**作用域原型继承**或**隔离作用域绑定**直接用父控制器（Create/Edit）准备好的状态。下面这些就是「隐形接口」，改名/改结构必然连锁出问题：

| 共享键 | 谁写入 | 谁读/改 | 改它会波及 |
|---|---|---|---|
| `$scope.patient` | Create=`patient.create()`；Edit=`openmrsPatientMapper.map()` | PatientCommonController、几乎所有指令、两个 request mapper | 模型字段增删 → 同时改 2 个 mapper + openmrsPatientMapper + 相关视图 |
| `$scope.createPatient` | 仅 Create 设 `true` | `patientCommonController.js`（`$watch('patientLoaded')` 里 `if(!createPatient)`：仅编辑跑 `setAttributesToBeDisabled` / 外部源回填） | 区分新建/编辑行为的开关，新增分支记得两边都想清楚 |
| `$scope.patientLoaded` | Create/Edit 加载完成置 `true` | PatientCommonController 显隐规则触发、地址指令 `$watch('address')` | 异步时序：编辑是先空对象后异步填充，指令靠 watch 等待 |
| `$scope.actions` | `<patient-action>` 挂 `followUpAction`/`submitSource`；Create/Edit 挂 `afterSave` | 控制器保存成功后 `actions.followUpAction(data)` | 改保存后跳转/开就诊逻辑 → 看 `patientAction.js`，不在控制器里 |
| `$scope.patientConfiguration` | `initialization.js` 写到 `$rootScope` | 控制器、mapper、identifiers、openmrsPatientMapper、视图 | 属性/标识符类型配置的总入口 |
| `$rootScope.patientIdentifiers` | 仅 Edit 拉取 | PatientCommonController 判断标识符是否已作废 | 仅编辑态存在，新建为 undefined，注意判空 |
| `patient.newlyAddedRelationships` / `deletedRelationships` / `relationships` | `patient.create()` 初始化；`patient-relationship` 指令增删 | Create/Edit 的 `addNewRelationships()` | 改关系逻辑 → 指令 + 两个控制器的拼装方式（见 §5） |

> 作用域层级（理解 bug 来源）：`$rootScope` → Create/Edit 控制器作用域 → `PatientCommonController`（`ng-controller` 子作用域）→ `ng-repeat`/`ng-switch`/`my-autocomplete` 再生子作用域。
> 公共视图里有些地方写成 `$parent.patient.givenName`（见 `patientcommon.html` 的 `my-autocomplete` 分支），就是因为指令又新建了一层作用域。**在公共视图里加输入控件时，注意你绑的是哪一层的 `patient`。**

公共视图里实际挂载的指令（`views/patientcommon.html`）：
- 地址：`address-fields`（`!addressHierarchy.showAddressFieldsTopDown` 时）或 `top-down-address-fields`（配置为 true 时）。**二选一由配置 `addressHierarchy.showAddressFieldsTopDown` 决定**，两者都绑 `patient.address`/`addressLevels`/`fieldValidation`/`strictAutocompleteFromLevel`。
- 额外标识符：`extra-patient-identifiers`（模板 `views/patientIdentifier.html`，`link` 里 `scope.controllerScope = scope.$parent` —— 直接读父级标识符）。
- 自定义属性：`attribute-types`（公共组件，传 `target-model="patient"`）。
- 关系：`patient-relationship patient="patient"`。

---

## 5. 新建 vs 编辑：到底哪里不一样（差异清单）

| 维度 | 新建 Create | 编辑 Edit | 代码锚点 |
|---|---|---|---|
| `$scope.patient` 来源 | `patient.create()`（空模型 + 默认值 + 按地点预填地址） | `openmrsPatientMapper.map(server)` | create:108-131 / edit:35-50 |
| 主标识符 UI | **可编辑**：号段下拉、`hasOldIdentifier`、registrationNumber 输入 | **只读**：legend 里显示 `primaryIdentifier.identifier` | newpatient.html:17-56 / editpatient.html:5-8 |
| 标识符请求体 | 含 `identifierSourceUuid`/`identifierPrefix`（支持自动生成），过滤条件 `选了号段 或 有值` | 含 `uuid`（保留服务端身份），**不带号段/前缀**，过滤条件 `有 uuid 或 有值` | createMapper:19-32 / updateMapper:46-59 |
| 清空已有标识符 | 不适用 | `Identifier.generate()`：原号清空且有 `uuid` → `voided=true`（作废而非删除） | models/identifier.js:53-60 |
| 人口学属性 | `AttributeFormatter().getMrsAttributes()`（直接格式化） | 自定义 `getMrsAttributes()`：**与 `openMRSPatient` 已存属性按 uuid 合并**，空值置 `voided=true` | createMapper:51 / updateMapper:76-110 |
| 关系拼装 | 仅 `newlyAddedRelationships` | `newlyAddedRelationships ＋ deletedRelationships`（带 `voided`） | create:133-143 / edit:101-111 / patientRelationship.js:29-36 |
| 失败语义 | `$http` promise 会 reject → 处理 412 号段跳跃 + 重复号 | strategy 吞掉 reject，靠 `data.error` 判断 | strategy:48-71 / create:172-196 / edit:92-98 |
| 保存后 | `afterSave` → `$state.go('patient.edit')` | `afterSave` → 仅提示，停留本页 | create:223 / edit:125 |
| 编辑专有加载 | — | `patientIdentifiers`、`isDigitized`、`readOnlyFields`、WhatsApp 按钮 | edit:25-80 |
| 出生日期格式 | `YYYY-MM-DD` | 完整 ISO（带时间） | createMapper:73-81 / updateMapper:112-120 |

> **判断口诀**：凡是涉及「标识符、人口学属性、关系」的改动，默认**新建和编辑两条链路都要改、两套单测都要补**，因为它们用的是**不同的 mapper / 不同的拼装代码**。

---

## 6. 隐含行为（不读代码就会漏的边界）

1. **防重复提交**：`<form single-submit="create()/update()">`。指令在 `ui/app/common/ui-helper/directives/singleSubmit.js`：提交时置 `ignoreSubmit=true`，在返回 promise 的 `.finally()` 里复位。
   ⮕ **`create()`/`update()` 必须始终返回 promise**（包括校验失败的 `$q.when({})` 分支）。若某个新分支返回 `undefined`，防重失效、可双击重复建档。改提交方法时务必保持「所有分支都 return promise」。
2. **号段跳跃确认（仅新建）**：服务端返回 `412` → 弹 `views/customIdentifierConfirmation.html` → 用户确认后带 `Jump-Accepted` 重试（`createPatientController.js:172-196`）。
3. **重复标识符提示**：`isIdentifierDuplicate` 字段**不是本模块设置的**，由公共 `httpErrorInterceptor`（`app.js` 模块依赖里声明）在拒绝响应上打标；控制器读 `response.isIdentifierDuplicate` / `response.message`（create:192-194）。改重复号提示要联动看该拦截器。
4. **未保存离开确认**：配置 `showSaveConfirmDialog` 开启后，`PatientCommonController` 监听 `$stateChangeStart` 和首页导航，弹 `saveConfirmation.html`（common:224-276）。
5. **新旧数据兼容（openmrsPatientMapper）**：`mapAttributes` 只映射**当前 `patientConfiguration` 里仍存在的属性类型**（`whereAttributeTypeExists` 过滤，openmrs:15-17,30-34）——服务端有、但配置已删的属性会被**静默丢弃**。新增属性类型时，编辑回显依赖它在配置里存在。
6. **图片只在改动时回传**：`patient.getImageData()` 仅当 `image` 以 `data` 开头才返回（models/patient.js:34-36）；编辑态 `image` 是 URL，所以不会误传旧图。两个 mapper 的 `setImage` 都依赖这一点。
7. **就诊重复保护**：`patientAction` 开就诊前 `checkIfActiveVisitExists`，同地点已有活动就诊会报 `VISIT_OF_THIS_PATIENT_AT_SAME_LOCATION_EXISTS`（patientAction.js:151-186）。

---

## 7. 改动影响矩阵（核心：按「改什么」查「动哪些文件 + 补哪些单测」）

> 用法：先在左列找到你的改动类型，右侧即是**必须同步检查**的文件与单测。带 ★ 的是最常被漏掉的。

| 你要改… | 需要动 / 检查的源码 | 需要补 / 改的单测 |
|---|---|---|
| **新增一个人口学属性字段** | `models/patient.js`（如需默认值）、`mappers/createPatientRequestMapper.js` ★、`mappers/updatePatientRequestMapper.js` ★（合并逻辑）、`mappers/openmrsPatientMapper.js` ★（回显 + 兼容）、`views/patientcommon.html` 或 `patientConfig` 驱动 | `mappers/createPatientRequestMapper.spec.js`、`updatePatientRequestMapper.spec.js`、`openmrsPatientMapper.spec.js`、`models/patient.spec.js` |
| **改主/额外标识符校验或生成** | `models/identifier.js`（`isIdentifierRequired`/`generate`/`map`）、`models/identifiers.js`、`directives/extraPatientIdentifiers.js` + `views/patientIdentifier.html`、新建主标识符块 `newpatient.html` ★、两个 request mapper 的 identifiers 段 ★ | `models/identifier.spec.js`、`identifiers.spec.js`、`createPatientRequestMapper.spec.js`、`updatePatientRequestMapper.spec.js` |
| **改地址层级行为/字段联动** | `services/addressHierarchyService.js`、`directives/addressFields.js` **和** `directives/topDownAddressFields.js` ★（两个都要，看配置走哪个）、`views/addressFields.html`/`topDownAddressFields.html` | `services/addressHierarchyService.spec.js`、`directives/addressFields.spec.js`、`topDownAddressFields.spec.js` |
| **改关系（增删/校验/作废）** | `directives/patientRelationship.js`、`createPatientController.js` 的 `addNewRelationships` ★、`editPatientController.js` 的 `addNewRelationships`（含 `deletedRelationships`）★、`mappers/*`（relationships 段） | `directives/patientRelationshipController.spec.js`、`createPatientController.spec.js`、`editPatientController.spec.js` |
| **改保存后跳转 / 开就诊 / 下一步动作** | `directives/patientAction.js` ★（`followUpAction`/`createVisit`）、Create/Edit 的 `afterSave`（两者不同）★ | `directives/patientAction.spec.js`、`createPatientController.spec.js`、`editPatientController.spec.js` |
| **改保存请求体结构 / 端点 / 失败语义** | `services/defaultPatientServiceStrategy.js` ★（create vs update 失败语义不对称）、`services/patientService.js`、对应 mapper | `services/patientService.spec.js`、`createPatientRequestMapper.spec.js`、`updatePatientRequestMapper.spec.js`、控制器 spec 的成功/失败分支 |
| **改就诊页（观察/encounter）** | `controllers/visitController.js`、`views/visit.html`、`encounterService`/`visitService` 用法 | `controllers/visitController.spec.js`、`services/encounterService.spec.js` |
| **改搜索/进入编辑入口** | `controllers/searchPatientController.js`、`views/search.html`、`controllers/navigationController.js` | `controllers/searchPatientController.spec.js` |
| **改全局配置/初始化** | `initialization.js` ★（写 `$rootScope` 的源头）、`models/patientConfig.js` | `models/patientConfig.spec.js`，并回归读取该配置的下游 spec |
| **改新建/编辑共用的人口学 UI 或显隐规则** | `controllers/patientCommonController.js`、`views/patientcommon.html` ★（两页共享，改一处影响两页） | `controllers/patientCommonController.spec.js` + 新建/编辑控制器 spec 回归 |

---

## 8. 单测：在哪、怎么跑、怎么补

**布局**：`ui/test/unit/registration/` 与源码近乎 1:1 镜像（`controllers/`、`services/`、`mappers/`、`models/`、`directives/`）。**改了 `X.js`，第一反应就是去找同名 `X.spec.js`。**

**运行**（在 `ui/` 目录）：
```
yarn test            # 跑全部单测
# 或用 grunt/karma 单跑某文件，描述块名见各 spec 顶部 describe(...)
```

**控制器 spec 的标准骨架**（参考 `controllers/createPatientController.spec.js:12-60`）：
```js
beforeEach(module('bahmni.registration'));
beforeEach(module('bahmni.common.models'));
beforeEach(module(function ($provide) {
    // 用 $provide.value 替换工厂（如 identifiers），用 jasmine.createSpyObj 造 service mock
}));
beforeEach(inject(function ($controller, $rootScope, $q, $httpBackend) { ... }));
// rootScopeMock.patientConfiguration = {...}  ← 几乎每个 spec 都要先铺这个共享配置
// $controller('CreatePatientController', { $scope, patient, patientService: mock, ... })
```
- service mock：`jasmine.createSpyObj('patientServiceMock', ['create'])`，用 `specUtil.createFakePromise()` / `$q` 模拟成功失败。
- **mapper spec** 直接 `new Bahmni.Registration.UpdatePatientRequestMapper()` 调用，并用真实 `patient` 工厂造输入（见 `mappers/updatePatientRequestMapper.spec.js:12-53`）。

**补测建议**：
- 改了 mapper：**断言请求体里具体字段**（identifiers 段、attributes 是否带 `voided`/`uuid`、日期格式），新建与编辑各一份。
- 改了控制器提交：覆盖**校验失败分支返回 `$q.when({})`**、成功回调、以及（新建）412/重复号分支。这能直接守住 §6.1 的「必须返回 promise」契约。
- 改了「新建/编辑差异」项：**两个控制器 spec 都要加**，不要只加一边。

---

## 9. 模块外但会咬你的依赖

| 能力 | 位置 | 说明 |
|---|---|---|
| 防重复提交 | `ui/app/common/ui-helper/directives/singleSubmit.js` | 见 §6.1，依赖你返回 promise |
| 重复标识符标记 | `httpErrorInterceptor`（`app.js` 模块依赖） | 在拒绝响应上设 `isIdentifierDuplicate`/`message` |
| 校验 | `Bahmni.Common.Util.ValidationUtil` | 新建/编辑共用 |
| 属性格式化 | `Bahmni.Common.Domain.AttributeFormatter` | 新建走它；编辑用本模块自定义合并 |
| 自定义属性渲染 | `attribute-types`（`bahmni.common.attributeTypes`） | 公共视图里渲染人口学属性 |
| 未保存确认弹窗模板 | `ui/app/common/ui-helper/views/saveConfirmation.html` | 由 PatientCommonController 触发 |
| 每部署可覆盖的字段校验 | 运行时动态加载的 `registration/fieldValidation.js` | `initialization.js:38-41` 注入，影响 `pattern-validate` 与显隐规则 |

---

## 10. 易踩陷阱清单（提交前自查）

- [ ] 改了 `$scope.patient` 的字段结构？→ `patient.js` + **两个** request mapper + `openmrsPatientMapper` 是否都同步？回显（编辑）测过没？
- [ ] 改的是「标识符/属性/关系」？→ 默认**新建和编辑两条链路 + 两套 spec**都要动。
- [ ] 改了 `create()`/`update()`？→ **每个分支都 `return` 了 promise** 吗（防重提交依赖）？
- [ ] 改了保存失败处理？→ 记得 update **不会 reject**（看 `data.error`），create **会 reject**（处理 412/重复号），两者不同。
- [ ] 改了地址？→ `address-fields` 和 `top-down-address-fields` **都**改了吗（配置二选一）？
- [ ] 改了保存后跳转/开就诊？→ 逻辑在 `patient-action`，且 `afterSave` 新建/编辑不同。
- [ ] 新增/删除属性类型？→ `openmrsPatientMapper` 只回显配置中存在的类型，旧数据会被静默丢弃，确认是否预期。
- [ ] 重命名了某个 `$scope.*` 共享键？→ 公共视图/指令是靠作用域继承读它的，全局搜一遍 `patientcommon.html` 与各指令。
