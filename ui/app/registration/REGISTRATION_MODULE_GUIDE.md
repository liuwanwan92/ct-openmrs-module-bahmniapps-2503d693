# Registration 模块开发指南

本文档面向接手病人注册/编辑功能的前端开发，目的是帮助你在改动前判断**影响范围**，避免"改了一个地方、漏了四个地方"的问题。

---

## 1. 页面入口与路由

所有路由定义在 `app.js`，使用 UI-Router：

| 路由 | URL | 状态名 | 控制器 | 视图模板 |
|------|-----|--------|--------|----------|
| 搜索病人 | `/search` | `search` | `SearchPatientController` | `views/search.html` |
| 新建病人 | `/patient/new` | `newpatient` | `CreatePatientController` | `views/newpatient.html` |
| 编辑病人 | `/patient/:patientUuid` | `patient.edit` | `EditPatientController` | `views/editpatient.html` |
| 就诊信息 | `/patient/:patientUuid/visit` | `patient.visit` | `VisitController` | `views/visit.html` |

**重要**：`newpatient` 和 `patient.edit` 共享 `views/patientcommon.html` 这个表单局部模板，并由 `PatientCommonController` 提供共享逻辑。改一个表单字段时，必须同时考虑新建和编辑两个入口。

每个路由的 `resolve` 都会先调用 `initialization()` 工厂函数，加载全部配置（标识符类型、地址层级、病人属性、就诊类型等），然后才进入控制器。

---

## 2. 分层架构与文件对应关系

```
路由 (app.js)
  └─ 控制器层 (controllers/)
       ├─ CreatePatientController   ← 新建
       ├─ EditPatientController     ← 编辑
       ├─ PatientCommonController   ← 两者共享
       └─ VisitController           ← 就诊信息
           │
           ▼
       服务层 (services/)
       ├─ patientService            ← CRUD 入口，对外暴露 create/update/get/search
       ├─ defaultPatientServiceStrategy ← 实际 HTTP 请求
       ├─ addressHierarchyService   ← 地址层级查询
       └─ patientAttributeService   ← 属性自动补全
           │
           ▼
       映射层 (mappers/)
       ├─ CreatePatientRequestMapper ← 病人模型 → 新建请求体
       ├─ UpdatePatientRequestMapper ← 病人模型 → 更新请求体
       └─ openmrsPatientMapper      ← API 响应 → 病人模型
           │
           ▼
       模型层 (models/)
       ├─ patient.js          ← 病人对象工厂
       ├─ patientConfig.js    ← 属性分区、标识符类型配置
       ├─ identifier.js       ← 单个标识符模型
       └─ identifiers.js      ← 标识符集合（primary/extra 分离）
           │
           ▼
       指令层 (directives/)
       ├─ addressFields.js         ← 地址（平铺模式）
       ├─ topDownAddressFields.js  ← 地址（级联模式）
       ├─ extraPatientIdentifiers  ← 额外标识符
       ├─ patientAction.js         ← 保存后动作（开始就诊/跳转）
       ├─ patientRelationship.js   ← 病人关系管理
       └─ printOptions.js          ← 打印
```

---

## 3. 一个改动会波及哪些文件——快速判断表

下面这张表是本模块最核心的内容。改动前，先在左列找到你要改的东西，然后看右列确认所有需要同步检查和修改的文件。

| 你要改的东西 | 必须同步检查/修改的文件 |
|-------------|----------------------|
| **表单新增/删除一个字段** | `patientcommon.html`（模板）、`createPatientController.js`（默认值）、`editPatientController.js`（回填）、`openmrsPatientMapper.js`（API→模型映射）、`createPatientRequestMapper.js`（模型→新建请求）、`updatePatientRequestMapper.js`（模型→更新请求）、`patientConfig.js`（如果字段需要分区或隐藏）、对应的 `.spec.js` 测试 |
| **标识符逻辑** | `identifier.js`（单标识符模型）、`identifiers.js`（集合创建和回填）、`createPatientRequestMapper.js`、`updatePatientRequestMapper.js`、`extraPatientIdentifiers.js`（指令）、`patientCommonController.js`（外部标识符扩展）、`views/patientIdentifier.html` |
| **地址层级** | `addressFields.js` 或 `topDownAddressFields.js`（看配置用哪个）、`addressHierarchyService.js`、`constants.js` 中的 `allAddressFileds` 数组、两个 Mapper 中的 `_.pick(patient.address, Constants.allAddressFileds)` |
| **校验规则** | `validationUtil.js`（通用校验入口）、`fieldValidation.js`（服务端下发的自定义校验器，运行时动态加载）、`visitController.js` 中的 `mandatoryValidate()`（就诊页的概念组校验）、`patternValidate` 指令（正则校验） |
| **保存后跳转逻辑** | `patientAction.js`（指令，控制"开始就诊"/"进入就诊详情"/跳转 URL）、`visitController.js`（就诊页保存）、`app.js` 中的 `run` 块（审计日志和状态切换） |
| **病人关系** | `patientRelationship.js`（指令）、`createPatientController.js` 中的 `addNewRelationships`、`editPatientController.js` 中的 `addNewRelationships`（注意：两者逻辑**不同**，见第 5 节） |
| **配置加载** | `initialization.js`（所有配置的加载入口）、`patientConfig.js`（配置模型）、`constants.js`（URL 和字段常量） |
| **审计日志** | `app.js` 的 `run` 块（状态切换时的日志）、`auditLogEventDetails.js`（状态名→事件类型映射）、`patientAction.js`（就诊创建时的日志）、`editPatientController.js` 的 `afterSave` |

---

## 4. 新建 vs 编辑：行为差异详解

这是最容易出 bug 的地方。两个控制器虽然共享 `patientcommon.html` 模板和 `PatientCommonController`，但在以下方面行为不同：

### 4.1 数据初始化

| 环节 | 新建 (`CreatePatientController`) | 编辑 (`EditPatientController`) |
|------|--------------------------------|-------------------------------|
| 数据来源 | `patient.create()` 创建空对象 | `patientService.get(uuid)` → `openmrsPatientMapper.map()` 从 API 回填 |
| 默认值填充 | `prepopulateDefaultsInFields()` 从 `patientInformation.defaults` 配置读取 | 不填默认值，数据全部来自服务端 |
| 地址预填 | `prepopulateFields()` 根据 `prepopulateFields` 配置从登录地点复制地址字段 | 不预填，地址来自已有数据 |
| 标识符 | `identifiers.create()` 创建新的标识符对象，根据 `preferences.identifierPrefix` 选择源 | `openmrsPatientMapper` 调用 `identifiers.mapIdentifiers()` 把已有标识符映射回模型 |
| 关系 | 初始 `relationships: []`，`newlyAddedRelationships: [{}]` | `openmrsPatientMapper` 的 `mapRelationships()` 回填已有关系 |
| 只读字段 | 无 | `setReadOnlyFields()` 根据 `readOnlyFields` 配置标记已有值的字段为只读 |
| `$scope.createPatient` | `true`（模板用于区分新建/编辑） | `undefined` |
| WhatsApp 按钮 | 不启用 | 根据 `enableWhatsAppButton` 配置和手机号是否存在决定 |

### 4.2 保存流程

| 环节 | 新建 | 编辑 |
|------|------|------|
| 校验 | `ValidationUtil.validate()` — 与编辑**相同**的校验入口 | `ValidationUtil.validate()` — **相同** |
| 关系处理 | `addNewRelationships()` — 仅过滤有 UUID 的新关系 | `addNewRelationships()` — 过滤新关系 **+ 合并 `deletedRelationships`**（编辑才有的逻辑） |
| HTTP 请求 | `patientService.create()` → `CreatePatientRequestMapper` → POST `/bahmnicore/patientprofile` | `patientService.update()` → `UpdatePatientRequestMapper` → POST `/bahmnicore/patientprofile/{uuid}` |
| 成功后 | 设置 `patient.uuid`、`patient.isNew`，调用 `actions.followUpAction()` 跳转到编辑页 | 调用 `successCallBack()` 刷新模型，调用 `actions.followUpAction()`，触发审计日志 |
| 失败处理 | HTTP 412（标识符跳跃）弹出确认对话框后重试 | `update` 的 `deferred.resolve(reason)` 把错误当成功处理（**注意：这是一个已知的设计选择，不是 bug**） |
| 审计日志 | 在 `app.js` 的 `run` 块中通过 `$stateChangeSuccess` 记录 | 在 `afterSave()` 中显式记录 + `app.js` 的 `run` 块也会记录 |

### 4.3 Mapper 差异——最容易漏改的地方

`CreatePatientRequestMapper` 和 `UpdatePatientRequestMapper` 的结构相似但有关键区别：

| 字段 | Create | Update |
|------|--------|--------|
| `names[0].uuid` | **不带** UUID（新建） | **带** UUID（更新已有名称） |
| `names[0].preferred` | `false` | `true` |
| `identifiers` 过滤条件 | `!isEmpty(selectedIdentifierSource) \|\| identifier !== undefined` | `uuid \|\| identifier`（有 UUID 或有值） |
| `identifiers` 字段 | 带 `identifierSourceUuid` 和 `identifierPrefix` | **不带** source 信息，带 `uuid` |
| `attributes` 处理 | 使用 `AttributeFormatter` 通用格式化 | 自定义 `getMrsAttributes()`，逐一对比已有属性，设置 `voided` 标记 |
| `birthdate` 格式 | `YYYY-MM-DD` | `YYYY-MM-DDTHH:mm:ss.SSSZZ`（**更精确**） |
| `personDateCreated` | 包含 | **不包含** |
| `relationships` | 始终包含 | 仅在 `patient.relationships` 存在时包含 |

**典型踩坑场景**：新增一个 person attribute 字段时，如果你只改了 `CreatePatientRequestMapper` 而忘了 `UpdatePatientRequestMapper`，新建的病人能正确保存，但编辑时这个字段不会被提交到后端，导致数据丢失。

---

## 5. 共享状态与隐含行为

### 5.1 `$rootScope` 上的共享状态

以下状态在初始化时设置，所有控制器和指令共享：

| 变量 | 设置位置 | 影响范围 |
|------|---------|---------|
| `$rootScope.patientConfiguration` | `initialization.js` | `PatientConfig` 实例，决定表单字段、分区、标识符类型 |
| `$rootScope.regEncounterConfiguration` | `initialization.js` | 就诊类型、默认就诊类型、登录地点→就诊类型映射 |
| `$rootScope.addressLevels` | `initialization.js` | 地址层级顺序，影响两个地址指令 |
| `$rootScope.genderMap` | `initialization.js` | 性别选项 |
| `$rootScope.relationshipTypes` | `initialization.js` | 关系类型选项 |
| `$rootScope.visitLocation` | `app.js` run 块 | 就诊创建时的地点 UUID |
| `$rootScope.patientIdentifiers` | `EditPatientController` | 编辑时加载的全部标识符，被 `patientCommonController` 的 `isIdentifierVoided()` 使用 |
| `$rootScope.extenstionPatient` | `PatientCommonController` | 外部标识符扩展回填的病人数据 |

### 5.2 未保存确认对话框

`PatientCommonController` 中注册了两个拦截：

1. **路由切换拦截**：监听 `$stateChangeStart`，当目标为 `/search` 或 `/patient/new` 时弹出确认框
2. **链接点击拦截**：`$rootScope.onHomeNavigate` 拦截首页导航

这两个拦截只在 `showSaveConfirmDialog` 配置为 `true` 且当前不在 `patient.visit` 状态时生效。

**注意**：`dontSaveButtonClicked` 标志位在控制器生命周期内持久存在，如果用户点了"不保存"，后续导航不会再弹确认框。

### 5.3 标识符跳跃确认（HTTP 412）

仅在**新建**时发生。当后端检测到标识符序列有较大跳跃时，返回 HTTP 412 状态码。`CreatePatientController` 会弹出 `customIdentifierConfirmation.html` 对话框让用户确认，确认后以 `Jump-Accepted: true` 请求头重试。

**编辑流程不会触发此行为**。

### 5.4 就诊创建流程（`patientAction` 指令）

保存病人后，`patientAction` 指令根据用户点击的按钮决定下一步：

```
用户点击保存
  └─ actions.followUpAction(patientProfileData)
       ├─ submitSource = 'save'       → 调用 afterSave()，留在当前页
       ├─ submitSource = 'startVisit' → createVisit()
       │    ├─ visitLocation 为空 → 跳回编辑页 + 报错
       │    ├─ 已有活跃就诊 → 报错提示
       │    └─ 创建就诊 → 跳转就诊页或 forwardUrl
       ├─ submitSource = 'enterVisitDetails' → 跳转就诊页
       ├─ submitSource = 'forwardAction' → 跳转配置的 forwardUrl
       └─ submitSource = 'configAction' → 按扩展配置处理
```

**容易遗漏的点**：`createVisit()` 失败时会 fallback 到 `patient.edit` 状态，而不是报错。

### 5.5 `AttributesConditions`——字段联动显示/隐藏

`initialization.js` 中初始化了 `Bahmni.Registration.AttributesConditions`，`PatientCommonController` 中的 `handleUpdate()` 和 `executeShowOrHideRules()` 负责在字段值变化时控制属性分区的显隐。

规则定义在外部 JS（通常由配置服务端下发），如果你改了属性分区逻辑，需要确认这里的规则是否需要适配。

### 5.6 外部标识符扩展（iframe 集成）

`PatientCommonController` 中的 `$scope.regExtPoints` 读取 `org.bahmni.registration.identifier` 扩展点。当存在扩展时，标识符字段旁会出现外部按钮，点击后通过 iframe 打开外部系统，通过 `postMessage` 接收病人数据并回填到表单。

回填逻辑在 `updateInfoFromExtSource()` 中，会同步更新标识符、地址、姓名、联系方式等字段，并根据 `nonEditable` 配置禁用部分字段。

---

## 6. 校验机制详解

校验分三层，不同页面使用不同组合：

### 6.1 通用属性校验（新建 + 编辑共用）

入口：`Bahmni.Common.Util.ValidationUtil.validate(patient, attributeTypes)`

流程：
1. 把 `patient` 对象递归展平（`flattenObject`），例如 `address.cityVillage`
2. 查找 `Bahmni.Registration.customValidator` 中对应字段的校验器
3. 执行校验器的 `method(field, value, config)`
4. 收集所有错误消息返回

`customValidator` 由 `initialization.js` 在启动时从配置服务端动态加载 `fieldValidation.js`。

**注意**：如果 `customValidator` 不存在（加载失败），`validate()` 直接返回空数组，即**所有校验通过**。这意味着如果校验脚本加载失败，病人可以不带任何校验直接保存。

### 6.2 就诊页概念组校验（仅 VisitController）

`mandatoryValidate()` 递归检查 `$scope.observations` 中所有标记了 `conceptUIConfig.required` 的观察项。这是就诊页独有的校验，和新建/编辑页面的校验完全独立。

### 6.3 正则校验（UI 层）

`patternValidate` 指令（在 `common/ui-helper/directives.js` 中）提供基于正则的实时字段校验，绑定在模板的 `ng-pattern` 上。

### 6.4 标识符校验

`identifier.js` 中的 `isIdentifierRequired()` 判断标识符是否必填：
- 如果 `hasOldIdentifier` 为 `true`（编辑时已存在）→ 必填
- 如果 `identifierType.required` 为 `true` 且**没有** identifier sources → 必填
- 其他情况 → 非必填

---

## 7. 失败回退与重复提交

### 7.1 新建失败

| 场景 | 行为 |
|------|------|
| 校验失败 | 显示错误消息，不发送请求，返回 `$q.when({})` |
| HTTP 412（标识符跳跃） | 弹出确认对话框，确认后以 `jumpAccepted=true` 重试 |
| 标识符重复（`isIdentifierDuplicate`） | 设置 `errorMessage`，在 spinner 结束后显示 |
| 其他 HTTP 错误 | 由 `$http` 的 error callback 处理，spinner 结束 |

### 7.2 编辑失败

`defaultPatientServiceStrategy.update()` 中有一个**特殊设计**：

```javascript
$http.post(url, data, config).then(function (result) {
    deferred.resolve(result);
}, function (reason) {
    deferred.resolve(reason);  // ← 错误也被 resolve，不是 reject
});
```

这意味着 `EditPatientController.update()` 的 `.then()` 回调**总是会被调用**，即使请求失败。控制器通过检查 `patientProfileData.error` 来判断是否有错误。

**注意**：这个设计意味着如果你在 `.then()` 链后面加了额外逻辑，它在请求失败时也会执行。

### 7.3 就诊创建失败

`patientAction.js` 中 `createVisit()` 的 visit 创建失败会 fallback 到 `patient.edit` 状态：

```javascript
spinner.forPromise($scope.visitControl.createVisitOnly(...).then(
    function (response) { /* 成功 → 跳转就诊页 */ },
    function () {
        $state.go('patient.edit', { patientUuid: $scope.patient.uuid });
    }
));
```

### 7.4 重复提交防护

- 新建和编辑都使用 `spinner.forPromise()` 包裹保存请求，在请求期间显示 loading 动画，防止用户重复点击
- 就诊页使用 `validate().then(save).then(afterSave)` 的 Promise 链，`spinner.forPromise` 包裹 `createPromise`
- **没有服务端幂等性保护**——如果用户在 spinner 消失后再次点击保存，会发送重复请求

---

## 8. 地址层级的两种模式

配置通过 `addressHierarchy` 决定使用哪种指令：

| 模式 | 指令 | 特点 |
|------|------|------|
| 平铺模式 | `addressFields.js` | 所有层级同时可输入，选择子级时自动回填父级 |
| 级联模式 | `topDownAddressFields.js` | 子级在父级选择前为只读，使用 `selectedAddressUuids` 和 `selectedUserGeneratedIds` 追踪层级 |

两种模式都依赖 `addressHierarchyService.search(fieldName, query, parentUuid)` 查询后端地址数据。级联模式额外传递 `parentUuid` 参数限制搜索范围。

**共同注意**：两个指令的 `init()` 函数都先 `reverse()` 再处理 `strictAutocompleteFromLevel`，然后再 `reverse()` 回来。如果你在地址指令中加了逻辑，注意不要被这个 reverse 搞乱顺序。

---

## 9. 测试指引

### 9.1 测试文件位置

所有测试在 `ui/test/unit/registration/` 下，结构与源码目录一一对应：

| 源码目录 | 测试文件 |
|---------|---------|
| `controllers/createPatientController.js` | `controllers/createPatientController.spec.js` |
| `controllers/editPatientController.js` | `controllers/editPatientController.spec.js` |
| `controllers/patientCommonController.js` | `controllers/patientCommonController.spec.js` |
| `controllers/visitController.js` | `controllers/visitController.spec.js` |
| `mappers/createPatientRequestMapper.js` | `mappers/createPatientRequestMapper.spec.js` |
| `mappers/updatePatientRequestMapper.js` | `mappers/updatePatientRequestMapper.spec.js` |
| `mappers/openmrsPatientMapper.js` | `mappers/openmrsPatientMapper.spec.js` |
| `models/identifier.js` | `models/identifier.spec.js` |
| `models/identifiers.js` | `models/identifiers.spec.js` |
| `models/patient.js` | `models/patient.spec.js` |
| `models/patientConfig.js` | `models/patientConfig.spec.js` |
| `services/patientService.js` | `services/patientService.spec.js` |
| `services/defaultPatientServiceStrategy.js` | `services/defaultPatientServiceStrategy.spec.js` |
| `services/addressHierarchyService.js` | `services/addressHierarchyService.spec.js` |
| `directives/addressFields.js` | `directives/addressFields.spec.js` |
| `directives/topDownAddressFields.js` | `directives/topDownAddressFields.spec.js` |
| `directives/patientAction.js` | `directives/patientAction.spec.js` |
| `directives/patientRelationship.js` | `directives/patientRelationshipController.spec.js` |

通用模块的相关测试：

| 源码 | 测试 |
|------|------|
| `common/util/validationUtil.js` | `common/util/validationUtil.spec.js` |
| `common/domain/services/visitService.js` | `common/domain/services/visitService.spec.js` |
| `common/patient/mappers/patientMapper.js` | `common/patient/mappers/patientMapper.spec.js` |

测试数据 fixtures 在 `ui/test/data/` 下：`patient.json`、`patientJson.json`、`patientAttributeType.json`、`addressHierarchyEntry.json`、`visit.json`、`encounter.json`。

### 9.2 改动时应该补哪些测试

| 你改了什么 | 必须补/更新的测试 |
|-----------|-----------------|
| 新增/修改表单字段 | `createPatientRequestMapper.spec.js`（新建请求体）、`updatePatientRequestMapper.spec.js`（更新请求体）、`openmrsPatientMapper.spec.js`（回填映射） |
| 修改标识符逻辑 | `identifier.spec.js`、`identifiers.spec.js`、两个 mapper 的 spec |
| 修改校验规则 | `validationUtil.spec.js`、对应的 controller spec（确保校验失败时不发送请求） |
| 修改保存后跳转 | `patientAction.spec.js`、`visitController.spec.js` |
| 修改地址层级 | `addressFields.spec.js` 或 `topDownAddressFields.spec.js`、`addressHierarchyService.spec.js` |
| 修改病人关系 | `patientRelationshipController.spec.js`、两个 controller 的 spec（注意 `addNewRelationships` 逻辑差异） |
| 修改只读字段逻辑 | `editPatientController.spec.js` |
| 修改配置加载 | 无独立 spec，需要在 `initialization` 相关测试或 controller spec 中覆盖 |

### 9.3 测试中容易遗漏的场景

- **新建 vs 编辑对称性**：给 `createPatientRequestMapper` 加了一个新字段的测试，别忘了给 `updatePatientRequestMapper` 也加
- **标识符 void 场景**：编辑时清空标识符值 → `identifier.generate()` 应该设 `voided = true`
- **地址级联清除**：改了父级地址 → 子级应该被清空（`clearFields` 逻辑）
- **关系删除合并**：编辑时 `addNewRelationships()` 会合并 `deletedRelationships`，新建时不会
- **HTTP 412 重试**：新建时标识符跳跃的确认→重试流程
- **就诊创建失败 fallback**：`patientAction` 中 `createVisitOnly` 失败应跳回 `patient.edit`
- **`update` 的错误 resolve**：`defaultPatientServiceStrategy.update()` 把错误当成功 resolve，测试需要模拟这种情况

---

## 10. 改动影响范围自查清单

在提交代码前，按以下清单逐项确认：

- [ ] **新建和编辑都测试了吗？** —— 打开 `/patient/new` 和 `/patient/:uuid` 分别验证
- [ ] **两个 Mapper 都改了吗？** —— `CreatePatientRequestMapper` 和 `UpdatePatientRequestMapper` 是否都包含了新字段
- [ ] **`openmrsPatientMapper` 回填了吗？** —— 编辑时新字段能从 API 响应正确映射到模型吗
- [ ] **`patientcommon.html` 模板兼容吗？** —— 模板是新建/编辑共用的，`ng-if="createPatient"` 条件是否正确
- [ ] **校验规则覆盖了吗？** —— 新字段如果需要校验，`fieldValidation.js` 中是否有对应规则
- [ ] **地址字段同步了吗？** —— 如果涉及地址，`allAddressFileds` 数组是否更新，两个地址指令是否都兼容
- [ ] **标识符逻辑一致吗？** —— 新建时的标识符生成和编辑时的标识符回填行为是否一致
- [ ] **保存后跳转正常吗？** —— 保存 → 开始就诊、保存 → 进入就诊详情、仅保存 三种路径都验证了吗
- [ ] **审计日志记录了吗？** —— 如果新增了状态切换或关键操作，`auditLogEventDetails.js` 是否需要更新
- [ ] **只读字段配置生效吗？** —— 编辑时新字段是否需要根据 `readOnlyFields` 配置变为只读
- [ ] **外部标识符扩展兼容吗？** —— `updateInfoFromExtSource()` 的回填逻辑是否覆盖新字段
- [ ] **对应的 spec 都更新了吗？** —— 参照第 9.2 节的表格逐项确认
