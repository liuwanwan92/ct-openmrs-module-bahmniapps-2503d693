# 患者登记与复诊接诊 — 前端行为说明文档

> 本文档基于 `ui/app/registration/` 模块的实际源码编写，旨在将分散在页面、服务、指令和测试中的业务规则集中描述，便于后续改动时快速定位影响范围并补测试。

---

## 目录

1. [模块总览与技术栈](#1-模块总览与技术栈)
2. [路由与状态机](#2-路由与状态机)
3. [初始化流程（resolve 阶段）](#3-初始化流程resolve-阶段)
4. [患者搜索与接诊入口（/search）](#4-患者搜索与接诊入口search)
5. [新建患者（/patient/new）](#5-新建患者patientnew)
6. [编辑患者（/patient/{uuid}）](#6-编辑患者patientuuid)
7. [保存后动作指令 patientAction](#7-保存后动作指令-patientaction)
8. [复诊接诊页（/patient/{uuid}/visit）](#8-复诊接诊页patientuuidvisit)
9. [地址层级联动](#9-地址层级联动)
10. [标识号（Identifier）处理](#10-标识号identifier处理)
11. [数据映射与提交载荷](#11-数据映射与提交载荷)
12. [表单验证与拦截保存](#12-表单验证与拦截保存)
13. [失败与错误场景下的界面表现](#13-失败与错误场景下的界面表现)
14. [审计日志（Audit Log）记录点](#14-审计日志audit-log记录点)
15. [关键文件索引](#15-关键文件索引)
16. [测试文件对应关系](#16-测试文件对应关系)
17. [改动影响分析速查表](#17-改动影响分析速查表)

---

## 1. 模块总览与技术栈

| 项目 | 说明 |
|------|------|
| 框架 | AngularJS 1.4.9 + UI-Router 0.2.18 |
| Angular 模块名 | `bahmni.registration`（声明于 `init.js`） |
| 测试框架 | Jasmine + Karma |
| 翻译 | `angular-translate`（`pascalprecht.translate`） |
| 对话框 | `ngDialog` |
| 后端 API 基础路径 | `{hostUrl}/openmrs/ws/rest/v1/` （REST WS v1）<br>`{hostUrl}/openmrs/ws/rest/v1/bahmnicore/` （Bahmni Core） |

### 模块依赖链（app.js 声明）

```
registration
├── ui.router
├── bahmni.registration          ← init.js 中声明的核心模块
├── authentication
├── bahmni.common.config / appFramework / photoCapture / obs / domain / models / uicontrols
├── bahmni.common.displaycontrol.* (observation, custom, pivottable, diagnosis, hint)
├── bahmni.common.i18n / routeErrorHandler / uiHelper / attributeTypes
├── RecursionHelper / ngSanitize / ngDialog / ngCookies
├── monospaced.elastic
└── pascalprecht.translate
```

---

## 2. 路由与状态机

定义文件：`ui/app/registration/app.js`

| 状态名 | 解析后 URL | 控制器 | 视图模板 | 用途 |
|--------|-----------|--------|---------|------|
| `search` | `/search` | `SearchPatientController` | `views/search.html` | 患者搜索（默认路由） |
| `newpatient` | `/patient/new` | `CreatePatientController` | `views/newpatient.html` | 新建患者 |
| `patient` | `/patient/:patientUuid` | *(抽象)* | *(嵌套容器)* | 患者相关子状态的父级 |
| `patient.edit` | `/patient/{uuid}?serverError` | `EditPatientController` | `views/editpatient.html` | 编辑已有患者 |
| `patient.visit` | `/patient/{uuid}/visit` | `VisitController` | `views/visit.html` | 复诊接诊（就诊信息录入） |
| `patient.printSticker` | `/patient/{uuid}/printSticker` | — | `views/notimplemented.html` | 打印贴纸（未实现） |

### 默认路由

```js
$urlRouterProvider.otherwise('/search');
```

当访问任何无效 URL 时，自动跳转到 `/search`。

### 状态嵌套关系

```
search                  ← 独立状态
newpatient              ← 独立状态
patient                 ← 抽象状态（不直接渲染）
├── patient.edit        ← 嵌套于 patient
├── patient.visit       ← 嵌套于 patient
└── patient.printSticker← 嵌套于 patient
```

### 状态切换时的审计日志

在 `app.js` 的 `.run()` 块中监听 `$stateChangeSuccess` 事件：

```
newpatient → patient.edit/visit   ⇒ 记录 "newpatient.save"
任意 → patient.edit               ⇒ 记录 "patient.view"
其他情况                          ⇒ 记录目标状态名
```

每次状态切换还会在 `$stateChangeStart` 时调用 `messagingService.hideMessages("error")` 清除错误消息。

---

## 3. 初始化流程（resolve 阶段）

文件：`ui/app/registration/initialization.js`

**每个路由状态**都有一个 `resolve: { initialize }` ，会在进入该状态前执行以下链式操作：

```
1. authenticator.authenticateUser()       ← 登录验证
2. appService.initApp('registration')     ← 加载应用配置和扩展点
3. appService.checkPrivilege("app:registration") ← 权限检查
4. configurations.load([...])             ← 批量加载配置：
     - encounterConfig（就诊类型）
     - patientAttributesConfig（患者属性）
     - identifierTypesConfig（标识号类型）
     - addressLevels（地址层级）
     - genderMap（性别映射）
     - relationshipTypeConfig / relationshipTypeMap
     - loginLocationToVisitTypeMapping（登录地点→就诊类型映射）
     - helpDeskNumber / quickLogoutComboKey / contextCookieExpirationTime
5. initAppConfigs()                       ← 设置 identifierPrefix
6. mapRelationsTypeWithSearch()           ← 给关系类型标注搜索方式（provider/patient）
7. locationService.getLoggedInLocation()  ← 获取当前登录地点
8. locationService.getFacilityVisitLocation() ← 获取设施就诊地点
9. loadValidators()                       ← 动态加载 fieldValidation.js
10. mergeFormConditions()                 ← 合并表单条件规则
```

### 初始化后挂在 `$rootScope` 上的全局配置

| 变量 | 来源 | 说明 |
|------|------|------|
| `regEncounterConfiguration` | `encounterConfig` | 就诊类型配置（含登录地点→就诊类型映射） |
| `encounterConfig` | `encounterConfig` | EncounterConfig 实例 |
| `patientConfiguration` | 患者属性+标识号+patientInformation | `PatientConfig` 实例 |
| `addressLevels` | `addressLevels` | 地址层级数组 |
| `fieldValidation` | app descriptor config | 字段验证规则 |
| `genderMap` | `genderMap` | 性别代码→翻译映射 |
| `relationshipTypes` / `relationshipTypeMap` | 关系类型配置 | 关系类型列表和搜索方式 |
| `visitLocation` | `locationService.getVisitLocation()` | 当前就诊地点 UUID（run 块中设置） |
| `loggedInLocation` | `locationService.getLoggedInLocation()` | 当前登录地点完整对象 |
| `facilityVisitLocation` | `locationService.getFacilityVisitLocation()` | 设施就诊地点 |

---

## 4. 患者搜索与接诊入口（/search）

控制器：`SearchPatientController`  
视图：`views/search.html`

### 搜索方式

| 方式 | 触发方法 | API 端点 | 说明 |
|------|---------|----------|------|
| 按姓名/地址/自定义属性 | `searchPatients()` | `GET /bahmnicore/patient?s=byIdOrNameOrVillage` | 通过 `$location.search()` 参数驱动，watch 变化自动搜索 |
| 按标识号 | `searchById()` | `GET /bahmnicore/patient/lucene` | 精确搜索，单结果时自动跳转 |

### 搜索结果行为

- **标识号搜索单结果**：自动跳转到 `searchByIdForwardUrl` 配置（默认 `/patient/{uuid}`）
- **标识号搜索多结果**：展示结果列表
- **标识号搜索无结果**：显示 `REGISTRATION_LABEL_COULD_NOT_FIND_PATIENT`
- **姓名搜索**：展示分页结果，支持 `nextPage()` 加载更多

### 搜索参数

搜索参数通过 `$location.search()` 与 URL 同步：

- `name` — 姓名
- `addressFieldValue` — 地址字段值
- `customAttribute` — 自定义属性值
- `programAttributeFieldValue` — 项目属性值
- `registrationNumber` — 标识号（标识号搜索专用）

### 权限检查

搜索前检查用户是否拥有以下任一权限：
- `View Patients`
- `Edit Patients`
- `Add Visits`
- `Delete Visits`

无权限时显示 `REGISTRATION_INSUFFICIENT_PRIVILEGE` 错误消息。

### 搜索结果扩展动作

搜索结果行可通过 `org.bahmni.registration.patient.search.result.action` 扩展点添加操作按钮（如打印），由 `doExtensionAction()` 处理。

---

## 5. 新建患者（/patient/new）

控制器：`CreatePatientController`  
视图：`views/newpatient.html` + `views/patientcommon.html`

### 初始化逻辑

```
1. patient.create()                    ← 创建空白 Patient 模型（含空标识号、空地址）
2. prepopulateDefaultsInFields()       ← 根据 patientInformation.defaults 配置预填默认值
   - 普通属性：直接赋值
   - Concept 类型：匹配答案后设为 {conceptUuid, value}
   - 日期类型：值为 "today" 时设为当天
3. expandSectionsWithDefaultValue()    ← 展开含有默认值字段的属性分组
4. prepopulateFields()                 ← 根据 prepopulateFields 配置从登录地点回填地址
```

### 提交流程 `$scope.create()`

```
1. addNewRelationships()               ← 过滤有效关系并清理临时字段
2. ValidationUtil.validate()           ← 对 patient 执行属性验证
   - 有错误 → messagingService.showMessage('error')，返回
3. spinner.forPromise(createPromise()) ← 显示加载动画
4. createPatient()
   a. patientService.create(patient, jumpAccepted)
      → patientServiceStrategy.create()
      → CreatePatientRequestMapper.mapFromPatient()
      → POST /bahmnicore/patientprofile
   b. 成功 → copyPatientProfileDataToScope()
      - 设置 patient.uuid / name / isNew / registrationDate
      - 调用 actions.followUpAction() 执行后续动作
   c. HTTP 412 (Precondition Failed)
      → 弹出标识号跳号确认对话框（customIdentifierConfirmation.html）
      → 用户确认 → createPatient(true) 重新提交（header: Jump-Accepted: true）
   d. 标识号重复（isIdentifierDuplicate）
      → 显示重复错误消息
```

### 保存成功后 `$scope.afterSave()`

```
messagingService.showMessage("info", "REGISTRATION_LABEL_SAVED")
$state.go("patient.edit", { patientUuid: patient.uuid })
```

**关键**：新建患者保存后**总是**跳转到 `patient.edit` 状态，不会停留在新建页面。

---

## 6. 编辑患者（/patient/{uuid}）

控制器：`EditPatientController`  
视图：`views/editpatient.html` + `views/patientcommon.html`

### 初始化逻辑

```
1. patientService.get(uuid)            ← GET /openmrs/ws/rest/v1/patientprofile/{uuid}?v=full
   → openmrsPatientMapper.map()       ← 将 OpenMRS 响应映射为本地 Patient 模型
   → setReadOnlyFields()              ← 根据 readOnlyFields 配置标记只读字段
   → expandDataFilledSections()       ← 展开有数据的属性分组
   → 设置 enableWhatsAppButton / relatedIdentifierAttribute
2. encounterService.getDigitized(uuid) ← 检查是否有已数字化的就诊记录
3. patientService.getAllPatientIdentifiers(uuid) ← 获取所有标识号（含已作废）
```

### 只读字段逻辑

由 `appService.getAppDescriptor().getConfigValue("readOnlyFields")` 配置：
- 只有当患者**已有该字段的值**时，才标记为只读
- 通过 `$scope.isReadOnly(field)` 在模板中检查

### 相关标识号（relatedIdentifierAttribute）

| 配置项 | 行为 |
|--------|------|
| `hideOrDisable: "hide"` | 当患者已有该属性值且等于 `hideOnValue` 时，**隐藏**整个选项 |
| `hideOrDisable: "disable"` | 始终显示但**禁用**复选框 |
| 未配置 | 正常显示 |

### 提交流程 `$scope.update()`

```
1. addNewRelationships()               ← 过滤有效关系 + 合并已删除的关系
2. ValidationUtil.validate()           ← 属性验证
3. patientService.update(patient, openMRSPatient)
   → UpdatePatientRequestMapper.mapFromPatient()
   → POST /bahmnicore/patientprofile/{uuid}
4. 成功 → successCallBack() 重新映射响应
   → actions.followUpAction() 执行后续动作
5. update 方法对失败做了 resolve（非 reject）处理：
   → deferred.resolve(reason)  ← 注意：即使 HTTP 失败也 resolve，不会产生 unhandled rejection
```

### 编辑页保存成功后 `$scope.afterSave()`

```
auditLogService.log(patientUuid, 'patient.edit', ...)
messagingService.showMessage("info", "REGISTRATION_LABEL_SAVED")
```

**注意**：编辑保存后**不跳转**，留在当前页面并重新映射响应数据。

---

## 7. 保存后动作指令 patientAction

文件：`ui/app/registration/directives/patientAction.js`  
模板：`views/patientAction.html`

该指令嵌入在 `newpatient.html` 和 `editpatient.html` 中，负责保存后的跳转逻辑。

### 初始化

```
1. 获取扩展点 editActionsConfig（org.bahmni.registration.patient.next）
2. 确定 defaultVisitType：
   - 优先从 loginLocationToVisitTypeMapping 按登录地点查找
   - 其次从 defaultVisitType 配置获取
3. 如果 patientUuid 存在 → 调用 visitService.search() 检查是否有当前地点的活动就诊
4. setForwardActionKey() 决定显示哪个按钮
```

### forwardActionKey 决策表

| 条件 | forwardActionKey | 按钮行为 |
|------|-----------------|---------|
| 有扩展配置 `editActionsConfig` | `configAction` | 使用配置的 forwardUrl |
| 有活动就诊 + 有 forwardUrlsForVisitTypes 匹配 | `forwardAction` | 按 forwardUrl 跳转 |
| 有活动就诊（无 forwardUrl 配置） | `enterVisitDetails` | 跳转到 `/patient/{uuid}/visit` |
| 无活动就诊 | `startVisit` | 创建新就诊（split-button 选择就诊类型） |

### `actions.followUpAction()` 分支逻辑

```
submitSource 值     →  执行
───────────────────────────────────────────
'startVisit'       →  createVisit()
'forwardAction'    →  goToForwardUrlPage()
'enterVisitDetails'→  goToVisitPage()
'configAction'     →  handleConfigAction()
'save'             →  $scope.afterSave()
```

### createVisit() 流程

```
1. 检查 visitLocation 是否为空
   → 空：跳转 patient.edit + 报错 "NO_LOCATION_TAGGED_TO_VISIT_LOCATION"
2. checkIfActiveVisitExists()
   → 存在：报错 "VISIT_OF_THIS_PATIENT_AT_SAME_LOCATION_EXISTS"
3. visitControl.createVisitOnly(patientUuid, visitLocation)
   → POST /openmrs/ws/rest/v1/visit
   → 成功：
     - 记录 OPEN_VISIT 审计日志
     - 有 forwardUrl → 跳转
     - 无 forwardUrl → goToVisitPage()
   → 失败：
     - 跳转 patient.edit
```

### 就诊类型选择（visitControl）

使用 `Bahmni.Common.VisitControl` 创建，数据源为 `regEncounterConfiguration.getVisitTypesAsArray()`，默认选中 `defaultVisitType`。

---

## 8. 复诊接诊页（/patient/{uuid}/visit）

控制器：`VisitController`  
视图：`views/visit.html`

### 初始化链（全部并行后串行）

```
$q.all([
  getPatient(),             ← patientService.get(uuid) → openmrsPatientMapper.map()
  getActiveEncounter(),     ← encounterService.find({ patientUuid, providerUuids, locationUuid, encounterTypeUuids: [REG] })
  searchActiveVisitsPromise()← visitService.search({ patient: uuid, includeInactive: false })
]).then(() => {
  getAllForms()              ← formService.getFormList(encounterUuid)
    .then(() => {
      getConceptSet()       ← 根据 visitType 构建 context
    })
})
```

### getActiveEncounter 的查询参数

```js
{
  patientUuid: patientUuid,
  providerUuids: [currentProvider.uuid],  // 如果当前 provider 有 uuid
  includeAll: false,
  locationUuid: loginLocationUuid,
  encounterTypeUuids: [regEncounterTypeUuid]  // "REG" 类型的 UUID
}
```

**含义**：只查找当前登录地点、当前接诊人员、REG 类型的活动就诊记录。如果已有活动就诊，会回填 `$scope.observations`。

### 活动就诊检查逻辑

```
searchActiveVisitsPromise()
→ visitService.search({ patient: uuid, includeInactive: false, v: "custom:(uuid,location:(uuid))" })
→ 过滤 location.uuid === visitLocationUuid 的结果
→ hasActiveVisit = results.length > 0
→ canCloseVisit = 用户有 closeVisitPrivilege/deleteVisitsPrivilege && hasActiveVisit
```

### 提交流程 `$scope.submit()`

```
validate() → save() → afterSave()
```

#### validate() 内部

```
1. mandatoryValidate()                  ← 遍历 observations，收集 required 的 concept
   - conceptGroupValidation() 递归检查 groupMembers
   - isValid() 检查所有必填项是否有值
2. isObservationFormValid()             ← 检查 observationForms 中各组件的 getValue().errors
3. contextChangeHandler.execute()       ← 执行上下文变更检查
   - allow === false → 显示 errorMessage 或 'REGISTRATION_LABEL_CORRECT_ERRORS'
4. 全部通过 → resolve
```

#### save() 内部

```js
$scope.encounter = {
  patientUuid: patient.uuid,
  locationUuid: loginLocationUuid,
  encounterTypeUuid: regEncounterTypeUuid,  // REG
  orders: [],
  drugOrders: [],
  extensions: {},
  observations: filteredObservations          // ObservationFilter 过滤 + formObservations 合并
}
// 设置 provider cookie
$bahmniCookieStore.put(grantProviderAccessDataCookieName, selectedProvider, ...)
// 提交
encounterService.create(encounter)
→ POST /bahmnicore/encounter
```

#### afterSave() 内部

```
1. 检查 afterVisitSaveForwardUrl 配置 → 有则跳转
2. 检查 redirectToDashboard 标志 → 有则跳转 dashboardUrl
3. 都没有 → $state.transitionTo(当前状态, 当前参数, { reload: true }) ← 原地刷新
4. 显示 'REGISTRATION_LABEL_SAVED' 成功消息
```

### 关闭就诊

```
closeVisitIfDischarged()
→ visitService.getVisitSummary(visitUuid)
→ 如果有 admissionDetails 但无 dischargeDetails（已入院未出院）
  → 报错 'REGISTRATION_VISIT_CANNOT_BE_CLOSED'
  → 记录 CLOSE_VISIT_FAILED 审计日志
→ 否则
  → 弹出确认对话框 "REGISTRATION_CONFIRM_CLOSE_VISIT"
  → 确认 → visitService.endVisit(visitUuid)
  → 跳转 /search
  → 记录 CLOSE_VISIT 审计日志
```

### "跳转到临床" 按钮

- 仅在用户有 `app:clinical` 权限且 `enableDashboardRedirect` 为 true 时显示
- 点击调用 `setDashboardRedirect()`，设置 `redirectToDashboard = true` 后执行 validate → save → afterSave

---

## 9. 地址层级联动

### 两种指令对比

| 特性 | `addressFields`（自底向上） | `topDownAddressFields`（自顶向下） |
|------|---------------------------|----------------------------------|
| 激活条件 | `addressHierarchyConfigs.showAddressFieldsTopDown` 为 falsy | `addressHierarchyConfigs.showAddressFieldsTopDown` 为 truthy |
| 搜索 API | `GET /module/addresshierarchy/ajax/getPossibleAddressHierarchyEntriesWithParents.form` | 同左 |
| 搜索参数 | `{ searchString, addressField, limit }` | `{ searchString, addressField, parentUuid, limit }` |
| parentUuid | **不传**（搜索全局匹配） | **传入**上一级选中项的 UUID（限定范围） |
| 选中回填 | 向上回填所有父级（parent chain） | 同左 |
| 清空子级 | 清空当前字段以下的所有子级 | 同左 |
| 只读控制 | 无 | `isReadOnly()` — 当 isStrictEntry 为 true 且父级未填写或父级值非法时禁用 |
| 编辑回填 | `$watch('address')` → selectedValue 映射 | 同左 + `populateSelectedAddressUuids()` 递归解析 UUID |
| strictAutocompleteFromLevel | 从该层级开始，所有下级强制为 strict entry | 同左 |

### 选中时的回填逻辑

```js
// addressFieldSelected(fieldName)
// 从选中项的 parent 链向上遍历
parentFields.forEach(function (parentField) {
    if (!parent) return;
    $scope.address[parentField] = parent.name;         // 回填到 patient.address
    $scope.selectedValue[parentField] = parent.name;    // 回填到 autocomplete 显示值
    parent = parent.parent;
});
```

**含义**：选择低层级地址时，高层级会被自动回填为选中项的父级路径。但高层级已有的值不会因为低层级清空而被清除——只有子级会被清空。

### 编辑患者时的地址回填

编辑模式下，`address` 从 `openmrsPatientMapper.map()` 中的 `preferredAddress` 获取。指令通过 `$watch('address')` 等待地址数据就绪后：
- `addressFields`：将 isStrictEntry 层级的值设为 selectedValue（使 autocomplete 显示已保存值）
- `topDownAddressFields`：额外调用 `populateSelectedAddressUuids()` 递归查询每级的 UUID，以便后续子级搜索能传入正确的 parentUuid

---

## 10. 标识号（Identifier）处理

### 模型结构

文件：`ui/app/registration/models/identifier.js` 和 `identifiers.js`

```
patient
├── primaryIdentifier     ← Identifier 实例（identifierType.primary === true）
│   ├── identifierType    ← 含 identifierSources 数组
│   ├── selectedIdentifierSource ← 当前选中的前缀来源
│   ├── registrationNumber       ← 用户输入的号码（不含前缀）
│   ├── identifier               ← 完整标识号 = prefix + registrationNumber
│   ├── hasOldIdentifier         ← 是否手动输入旧 ID
│   └── uuid / voided / preferred
└── extraIdentifiers[]    ← 非主标识号数组
    └── 每个都是 Identifier 实例
```

### 标识号创建 vs 编辑行为

| 场景 | 行为 |
|------|------|
| **新建**：有 identifierSources | 下拉选前缀 + 输入 registrationNumber → `generate()` 拼接 identifier |
| **新建**：无 identifierSources | 直接输入 registrationNumber（由后端 idgen 自动生成） |
| **新建**：勾选"Enter ID" | `hasOldIdentifier = true`，允许手动输入 |
| **编辑**：已有标识号 | `identifier.map()` 从 OpenMRS 数据回填 |
| **编辑**：清空 registrationNumber | `generate()` 中 `uuid` 存在时设 `voided = true` |

### generate() 逻辑

```js
prototype.generate = function () {
    if (this.registrationNumber && this.registrationNumber.length > 0) {
        this.identifier = this.selectedIdentifierSource
            ? this.selectedIdentifierSource.prefix + this.registrationNumber
            : this.registrationNumber;
        this.voided = false;
    } else if (this.uuid) {
        this.voided = true;  // 已有 UUID 但清空了号码 → 标记作废
    }
};
```

### 标识号跳号确认（HTTP 412）

```
CreatePatientController.createPatient()
→ POST /bahmnicore/patientprofile
→ 响应 HTTP 412
→ response.data = [{ sizeOfJump, identifierType }, ...]
→ 弹出 ngDialog (customIdentifierConfirmation.html)
→ 用户选"是" → createPatient(true)
→ 请求头加 Jump-Accepted: true
```

### 扩展标识号（Extension Identifier）

`PatientCommonController` 中的 `regExtPoints` 支持通过扩展点 `org.bahmni.registration.identifier` 接入外部标识号系统：

```
openIdentifierPopup(identifierType, action)
→ 打开 iframe 加载扩展 URL
→ 监听 window postMessage
→ 收到 patient 数据 → updateInfoFromExtSource()
  - 匹配 extraIdentifiers 的类型
  - 回填 registrationNumber 并调用 generate()
  - 根据 extensionParams 回填地址、姓名、联系方式
  - 根据 nonEditable 配置禁用部分属性
```

---

## 11. 数据映射与提交载荷

### 新建患者载荷（CreatePatientRequestMapper）

文件：`ui/app/registration/mappers/createPatientRequestMapper.js`

```js
POST /bahmnicore/patientprofile
{
  patient: {
    person: {
      names: [{ givenName, middleName, familyName, display, preferred: false }],
      addresses: [_.pick(patient.address, allAddressFileds)],
      birthdate: "YYYY-MM-DD",
      birthdateEstimated: boolean,
      gender: string,
      birthtime: "YYYY-MM-DDTHH:mm:ss",
      personDateCreated: Date,
      attributes: [...],           // AttributeFormatter 格式化
      dead: boolean,
      deathDate: "YYYY-MM-DD",
      causeOfDeath: "uuid" | "",
      uuid: string                 // 仅编辑时有值
    },
    identifiers: [{
      identifier: string,
      identifierSourceUuid: string,
      identifierPrefix: string,
      identifierType: "uuid",
      preferred: boolean,
      voided: boolean
    }],
    uuid: string
  },
  image: "base64...",              // 仅当有拍照数据时
  relationships: [...]
}
```

### 编辑患者载荷（UpdatePatientRequestMapper）

文件：`ui/app/registration/mappers/updatePatientRequestMapper.js`

```js
POST /bahmnicore/patientprofile/{uuid}
{
  patient: {
    person: {
      names: [{ uuid: "已有名称UUID", givenName, middleName, familyName, display, preferred: true }],
      addresses: [_.pick(patient.address, allAddressFileds)],
      birthdate: "YYYY-MM-DDTHH:mm:ss.SSSZZ",  // 注意：格式比新建更完整
      birthdateEstimated: boolean,
      birthtime: "YYYY-MM-DDTHH:mm:ss",
      gender: string,
      attributes: [...],           // 含 uuid（已有属性）或无 uuid（新属性），空值时 voided: true
      dead: boolean,
      deathDate: "YYYY-MM-DD",
      causeOfDeath: "uuid" | ""
    },
    identifiers: [{                // 仅含非空标识号
      uuid: string,
      identifier: string,
      identifierType: "uuid",
      preferred: boolean,
      voided: boolean
    }]
  },
  image: "base64...",
  relationships: [...]             // 仅当 patient.relationships 存在时
}
```

### 关键差异：新建 vs 编辑载荷

| 字段 | 新建 | 编辑 |
|------|------|------|
| `person.names[0].preferred` | `false` | `true` |
| `person.names[0].uuid` | 无 | 有（沿用原始名称 UUID） |
| `birthdate` 格式 | `YYYY-MM-DD` | `YYYY-MM-DDTHH:mm:ss.SSSZZ` |
| `personDateCreated` | 有 | 无 |
| `identifiers` 过滤 | 有 source 或有 identifier 值 | 有 uuid 或有 identifier |
| `relationships` | 始终包含 | 仅当 patient.relationships 存在时 |

### 就诊接诊载荷（VisitController.save）

```js
POST /bahmnicore/encounter
{
  patientUuid: string,
  locationUuid: loginLocationUuid,
  encounterTypeUuid: regEncounterTypeUuid,
  orders: [],
  drugOrders: [],
  extensions: {},
  observations: [...]             // ObservationFilter 过滤 + formObservations 合并
}
```

### OpenMRS 响应 → 本地模型映射（openmrsPatientMapper）

文件：`ui/app/registration/mappers/openmrsPatientMapper.js`

```
openmrsPatient.patient.uuid             → patient.uuid
openmrsPatient.patient.person.preferredName → givenName / middleName / familyName
openmrsPatient.patient.person.birthdate  → patient.birthdate（解析日期）+ patient.age（计算）
openmrsPatient.patient.person.gender     → patient.gender
openmrsPatient.patient.person.preferredAddress → patient.address
openmrsPatient.patient.person.birthtime  → patient.birthtime
openmrsPatient.patient.person.attributes → 按 patientConfiguration 映射
  - Concept 类型 → { conceptUuid, value }
  - AttributableDate → 解析为 Date
  - 其他 → 直接赋值
openmrsPatient.patient.identifiers       → identifiers.mapIdentifiers()
openmrsPatient.relationships             → patient.relationships + newlyAddedRelationships
```

---

## 12. 表单验证与拦截保存

### 新建/编辑页的验证

```js
// CreatePatientController.create() / EditPatientController.update()
var errorMessages = Bahmni.Common.Util.ValidationUtil.validate(
    $scope.patient,
    $scope.patientConfiguration.attributeTypes
);
if (errorMessages.length > 0) {
    errorMessages.forEach(msg => messagingService.showMessage('error', msg));
    return $q.when({});  // 阻止后续流程
}
```

### 就诊接诊页的验证（三层）

```
1. mandatoryValidate()
   → 遍历 observations 递归收集 conceptUIConfig.required === true 的项
   → 检查每项是否 hasValue() / value 非空 / getValues() 非空

2. isObservationFormValid()
   → 遍历 observationForms 组件
   → component.getValue().errors 存在时 → 报错

3. contextChangeHandler.execute()
   → 检查所有注册的 contextChange 回调
   → allow === false 时拦截
```

### 未保存确认对话框

`PatientCommonController` 中，当 `showSaveConfirmDialog` 配置为 true 时：
- 监听 `$stateChangeStart` 事件
- 目标为 `/search` 或 `/patient/new` 时弹出确认框
- 用户可选"继续不保存"或"取消跳转"
- `patient.visit` 状态不受此对话框影响（代码显式排除）

---

## 13. 失败与错误场景下的界面表现

### 新建患者

| 场景 | 表现 |
|------|------|
| 属性验证失败 | `messagingService.showMessage('error', msg)` 逐条显示，不发送请求 |
| 标识号跳号 (HTTP 412) | 弹出 `customIdentifierConfirmation.html` 对话框 |
| 标识号重复 | 显示后端返回的 `response.message` |
| 创建就诊失败 | `patientAction` 中 visit 创建失败 → 跳转 `patient.edit` |
| visitLocation 为空 | 跳转 `patient.edit` + 报错 `NO_LOCATION_TAGGED_TO_VISIT_LOCATION` |
| 已有活动就诊 | 报错 `VISIT_OF_THIS_PATIENT_AT_SAME_LOCATION_EXISTS` |

### 编辑患者

| 场景 | 表现 |
|------|------|
| 属性验证失败 | 同新建 |
| 更新请求失败 | `patientServiceStrategy.update()` 用 `deferred.resolve(reason)` 而非 reject，**不会产生 unhandled rejection**；`patientProfileData.error` 存在时不调用 followUpAction |
| serverError URL 参数 | 可通过 `?serverError` query 参数传递错误状态 |

### 就诊接诊

| 场景 | 表现 |
|------|------|
| 表单验证失败 | `messagingService.showMessage('error', 'REGISTRATION_LABEL_CORRECT_ERRORS')` |
| 必填 concept 未填 | `messagingService.showMessage('error', 'REGISTRATION_LABEL_ENTER_MANDATORY_FIELDS')` |
| observationForm 组件报错 | `messagingService.showMessage('error', 'REGISTRATION_FORM_ERRORS_MESSAGE_KEY')` |
| contextChangeHandler 拒绝 | 显示自定义 errorMessage 或默认错误 |
| 就诊关闭失败（已入院未出院） | `messagingService.showMessage("error", 'REGISTRATION_VISIT_CANNOT_BE_CLOSED')` |
| 关闭就诊确认 | 原生 `$window.confirm()` 对话框 |

---

## 14. 审计日志（Audit Log）记录点

| 操作 | 事件类型 | 触发位置 |
|------|---------|---------|
| 新建患者 → 编辑/就诊 | `newpatient.save` | `app.js` run 块 $stateChangeSuccess |
| 查看患者 | `patient.view` | `app.js` run 块 $stateChangeSuccess |
| 编辑患者保存 | `patient.edit` | `EditPatientController.afterSave()` |
| 创建就诊 | `OPEN_VISIT` | `patientAction.js` createVisit() |
| 编辑就诊 | `EDIT_ENCOUNTER` | `VisitController.save()` |
| 关闭就诊 | `CLOSE_VISIT` | `VisitController.closeVisit()` |
| 关闭就诊失败 | `CLOSE_VISIT_FAILED` | `VisitController.closeVisitIfDischarged()` |

所有日志均附带 `MODULE_LABEL_REGISTRATION_KEY` 模块标识。

---

## 15. 关键文件索引

### 控制器

| 文件路径 | 职责 |
|----------|------|
| `controllers/searchPatientController.js` | 患者搜索（姓名/地址/标识号/属性） |
| `controllers/createPatientController.js` | 新建患者表单及提交 |
| `controllers/editPatientController.js` | 编辑患者表单及提交 |
| `controllers/patientCommonController.js` | 新建/编辑共享逻辑（姓名、性别、属性显隐、确认对话框、扩展标识号） |
| `controllers/visitController.js` | 复诊接诊（observations、encounter 创建、就诊关闭） |
| `controllers/navigationController.js` | 顶部导航栏 |

### 服务

| 文件路径 | 职责 |
|----------|------|
| `services/patientService.js` | 患者 CRUD 门面：search / get / create / update / getAllPatientIdentifiers / updateImage |
| `services/defaultPatientServiceStrategy.js` | HTTP 层：实际 REST 调用 |
| `services/addressHierarchyService.js` | 地址层级搜索 |
| `services/patientAttributeService.js` | 属性自动完成搜索 |
| `services/registrationCardPrinter.js` | 登记卡打印 |
| `../common/domain/services/visitService.js` | 就诊 CRUD |
| `../common/domain/services/encounterService.js` | 就诊记录 CRUD |
| `../common/patient/services/patientService.js` | 跨模块通用患者服务 |

### 指令

| 文件路径 | 职责 |
|----------|------|
| `directives/addressFields.js` | 自底向上地址联动 |
| `directives/topDownAddressFields.js` | 自顶向下地址联动（含 parentUuid 限定和只读控制） |
| `directives/patientAction.js` | 保存后动作（创建就诊/跳转就诊/配置动作） |
| `directives/extraPatientIdentifiers.js` | 额外标识号渲染 |
| `directives/patientRelationship.js` | 患者关系管理 |
| `directives/printOptions.js` | 打印选项 |

### 数据映射器

| 文件路径 | 职责 |
|----------|------|
| `mappers/createPatientRequestMapper.js` | Patient → 创建载荷 |
| `mappers/updatePatientRequestMapper.js` | Patient → 更新载荷 |
| `mappers/openmrsPatientMapper.js` | OpenMRS 响应 → Patient 模型 |

### 模型

| 文件路径 | 职责 |
|----------|------|
| `models/patient.js` | Patient 工厂（含年龄计算、出生日期计算） |
| `models/identifier.js` | Identifier 类（generate / map / clearRegistrationNumber） |
| `models/identifiers.js` | 标识号集合工厂（create / mapIdentifiers） |
| `models/patientConfig.js` | PatientConfig（属性分组、标识号类型） |
| `models/registrationEncounterConfig.js` | 就诊类型配置（默认就诊类型、地点映射） |
| `models/preferences.js` | 用户偏好（标识号前缀） |

### 配置与入口

| 文件路径 | 职责 |
|----------|------|
| `app.js` | 路由定义、$httpProvider 配置、审计日志监听 |
| `init.js` | Angular 模块声明 |
| `initialization.js` | 初始化链（认证、配置加载、权限检查） |
| `constants.js` | URL 常量、地址字段列表、默认配置值 |
| `defaults.js` | 默认值（maxAutocompleteResults: 20） |

### 视图模板

| 文件路径 | 职责 |
|----------|------|
| `views/search.html` | 搜索页 |
| `views/newpatient.html` | 新建患者页（含 patientcommon + patientAction） |
| `views/editpatient.html` | 编辑患者页（含 patientcommon + patientAction） |
| `views/patientcommon.html` | 共享表单区域（姓名/性别/年龄/地址/标识号/属性/关系/死亡信息） |
| `views/visit.html` | 就诊接诊页（患者摘要 + observations + 关闭就诊） |
| `views/patientAction.html` | 保存后动作按钮区 |
| `views/customIdentifierConfirmation.html` | 标识号跳号确认对话框 |

---

## 16. 测试文件对应关系

### 控制器测试

| 测试文件 | 覆盖的控制器/行为 |
|----------|------------------|
| `controllers/createPatientController.spec.js` | 新建患者：默认值回填、创建请求、412 跳号、保存后跳转 |
| `controllers/editPatientController.spec.js` | 编辑患者：加载回填、只读字段、更新请求、WhatsApp |
| `controllers/searchPatientController.spec.js` | 搜索：按姓名/标识号/地址、分页、权限检查、结果映射 |
| `controllers/patientCommonController.spec.js` | 共享逻辑：确认对话框、属性显隐、姓名字段、caste 回填、扩展标识号 |
| `controllers/visitController.spec.js` | 就诊接诊：observations 加载、验证、保存、关闭就诊、dashboard 跳转 |

### 指令测试

| 测试文件 | 覆盖的指令/行为 |
|----------|----------------|
| `directives/addressFields.spec.js` | 地址联动：选中回填、子级清空、strictAutocompleteFromLevel |
| `directives/topDownAddressFields.spec.js` | 自顶向下地址：parentUuid 传递、只读控制、UUID 回填 |
| `directives/patientAction.spec.js` | 保存后动作：活动就诊检查、创建就诊、跳转逻辑 |
| `directives/patientRelationshipController.spec.js` | 关系管理：搜索、添加、删除 |

### 服务测试

| 测试文件 | 覆盖的服务/行为 |
|----------|----------------|
| `services/patientService.spec.js` | 患者搜索/创建/更新/图片更新 |
| `services/defaultPatientServiceStrategy.spec.js` | HTTP 层：API 调用、请求头、URL 拼接 |
| `services/addressHierarchyService.spec.js` | 地址搜索：参数传递、结果格式化 |
| `services/patientAttributeService.spec.js` | 属性搜索 |
| `services/encounterService.spec.js` | 就诊记录服务（registration 上下文） |

### 映射器测试

| 测试文件 | 覆盖的映射行为 |
|----------|---------------|
| `mappers/createPatientRequestMapper.spec.js` | 新建载荷：标识号过滤、地址 pick、出生日期计算 |
| `mappers/updatePatientRequestMapper.spec.js` | 更新载荷：属性 voided 处理、标识号过滤、名称 UUID 保留 |
| `mappers/openmrsPatientMapper.spec.js` | 响应映射：属性类型处理、关系映射、标识号映射 |

### 模型测试

| 测试文件 | 覆盖的模型行为 |
|----------|---------------|
| `models/identifier.spec.js` | generate()、map()、hasIdentifierSources()、isIdentifierRequired() |
| `models/identifiers.spec.js` | create()、mapIdentifiers()、primary/extra 分离 |
| `models/patient.spec.js` | 年龄计算、出生日期计算、fullNameLocal、getImageData |
| `models/patientConfig.spec.js` | 属性分组、标识号类型配置 |

### 通用服务测试（与登记模块强相关）

| 测试文件 | 覆盖的服务 |
|----------|-----------|
| `common/domain/services/visitService.spec.js` | 就诊 CRUD 操作 |
| `common/patient/services/patientService.spec.js` | 跨模块患者服务 |
| `common/models/visitSummary.spec.js` | 就诊摘要模型（入院/出院判断） |

---

## 17. 改动影响分析速查表

> 当你要修改以下功能时，需要关注的相关文件和应补测试的位置。

### 修改"新建患者"提交逻辑

| 影响范围 | 文件 |
|----------|------|
| 控制器 | `createPatientController.js` |
| 映射器 | `createPatientRequestMapper.js` |
| 服务层 | `patientService.js` → `defaultPatientServiceStrategy.js` |
| 后续动作 | `patientAction.js`（followUpAction） |
| 模型 | `patient.js`, `identifier.js`, `identifiers.js` |
| **应补测试** | `createPatientController.spec.js`, `createPatientRequestMapper.spec.js`, `patientAction.spec.js` |

### 修改"编辑患者"提交逻辑

| 影响范围 | 文件 |
|----------|------|
| 控制器 | `editPatientController.js` |
| 映射器 | `updatePatientRequestMapper.js` |
| 服务层 | `patientService.js` → `defaultPatientServiceStrategy.js` |
| 后续动作 | `patientAction.js`（followUpAction） |
| **应补测试** | `editPatientController.spec.js`, `updatePatientRequestMapper.spec.js` |

### 修改"就诊接诊"保存逻辑

| 影响范围 | 文件 |
|----------|------|
| 控制器 | `visitController.js`（validate/save/afterSave） |
| 服务层 | `encounterService.create()` |
| 就诊生命周期 | `visitService.search()`, `visitService.endVisit()`, `visitService.getVisitSummary()` |
| **应补测试** | `visitController.spec.js`, `encounterService.spec.js` |

### 修改"地址联动"

| 影响范围 | 文件 |
|----------|------|
| 指令 | `addressFields.js` 或 `topDownAddressFields.js` |
| 服务 | `addressHierarchyService.js` |
| 模板 | `addressFields.html` / `topDownAddressFields.html` |
| 共享模板 | `patientcommon.html`（地址区域引用） |
| **应补测试** | `addressFields.spec.js` / `topDownAddressFields.spec.js`, `addressHierarchyService.spec.js` |

### 修改"标识号处理"

| 影响范围 | 文件 |
|----------|------|
| 模型 | `identifier.js`, `identifiers.js` |
| 映射器 | `createPatientRequestMapper.js`, `updatePatientRequestMapper.js` |
| 指令 | `extraPatientIdentifiers.js` |
| 共享控制器 | `patientCommonController.js`（扩展标识号回填） |
| **应补测试** | `identifier.spec.js`, `identifiers.spec.js`, `createPatientRequestMapper.spec.js`, `updatePatientRequestMapper.spec.js` |

### 修改"保存后跳转"

| 影响范围 | 文件 |
|----------|------|
| 指令 | `patientAction.js` |
| 模板 | `patientAction.html` |
| 控制器 | `createPatientController.js`（afterSave 跳转 edit）, `editPatientController.js`（afterSave 不跳转） |
| 就诊相关 | `visitService.js`, `Bahmni.Common.VisitControl` |
| **应补测试** | `patientAction.spec.js`, `visitService.spec.js` |

### 修改"搜索逻辑"

| 影响范围 | 文件 |
|----------|------|
| 控制器 | `searchPatientController.js` |
| 服务层 | `patientService.js`（search/searchByIdentifier/searchByNameOrIdentifier） |
| HTTP 层 | `defaultPatientServiceStrategy.js`（search 端点选择） |
| **应补测试** | `searchPatientController.spec.js`, `patientService.spec.js` |

---

> **文档维护说明**：本文档应随代码变更同步更新。当新增路由、控制器或服务时，请在对应章节添加条目。当新增配置项时，请在相关章节的配置表中补充说明。
