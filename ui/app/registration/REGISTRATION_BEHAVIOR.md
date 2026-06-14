# 患者登记 / 接诊（Registration）前端行为说明

> 适用范围：`ui/app/registration/`（Bahmni Apps 的注册模块）以及它依赖的少量 `ui/app/common/` 服务。
> 目的：把「新建患者、编辑患者、搜索后接诊、地址层级联动、标识号处理、已有就诊回填」这些**散在页面/控制器/服务/测试里的实际规则**按真实操作流程串起来，并把**路由、控制器/服务、请求端点、现有测试**对应上，方便改动的人据此补测试，而不是只看页面猜。
>
> 技术栈一句话：纯前端，**AngularJS + ui-router**。本文里说的「控制器/服务」就是 Angular 的 controller / factory；「请求映射」指这些服务实际打到的 **REST 端点 URL**（后端在另一个仓库，本仓库不含 Java）。
>
> 维护约定：**改任何一个入口前，先在第 8 节「测试对应表」找到相关 spec；改完按第 9 节 checklist 跑对应 spec。** 本文引用的代码位置写成 `文件:行号`，行号会随改动漂移，以函数名为准。

---

## 1. 模块地图（文件 ↔ 职责 ↔ 测试）

| 类型 | 文件 | 职责 | 对应 spec |
|---|---|---|---|
| 路由/启动 | `app.js` | ui-router 6 个 state、`.run()` 里的审计日志与 visitLocation 初始化 | （无专门 spec，被各控制器 spec 间接覆盖） |
| 启动 | `initialization.js` | 路由 `resolve` 里跑的初始化：鉴权→加载配置→`$rootScope.patientConfiguration` / `regEncounterConfiguration` / `addressLevels` / `genderMap` / `loggedInLocation` 等 | — |
| 常量 | `constants.js` | 所有 REST 端点前缀、`allAddressFileds`、默认 URL | — |
| 控制器 | `controllers/createPatientController.js` | **新建患者**：预填默认值、组装提交、412 跳号确认、重复标识号提示 | `controllers/createPatientController.spec.js` |
| 控制器 | `controllers/editPatientController.js` | **编辑患者**：加载回填、只读字段、组装更新、WhatsApp | `controllers/editPatientController.spec.js` |
| 控制器 | `controllers/patientCommonController.js` | **新建/编辑共用**：第三方标识号来源回填、未保存离开拦截、死亡概念、show/hide 规则、autocomplete、caste 同步 | `controllers/patientCommonController.spec.js` |
| 控制器 | `controllers/searchPatientController.js` | **搜索**：按号 / 按姓名地址、权限校验、结果映射、分页、结果行动作 | `controllers/searchPatientController.spec.js` |
| 控制器 | `controllers/visitController.js` | **接诊/就诊**：加载已有 encounter 回填、校验、提交 encounter、关闭就诊 | `controllers/visitController.spec.js` |
| 服务 | `services/patientService.js` | 患者读/搜/建/改的对外门面，转发给 strategy | `services/patientService.spec.js` |
| 服务 | `services/defaultPatientServiceStrategy.js` | **真正发 HTTP 的地方**：create/update/get/search/generateIdentifier | `services/defaultPatientServiceStrategy.spec.js` |
| 服务 | `services/addressHierarchyService.js` | 地址层级联想查询 + 结果映射 | `services/addressHierarchyService.spec.js` |
| 服务 | `services/patientAttributeService.js` | 人员属性 autocomplete | `services/patientAttributeService.spec.js` |
| 组装 | `mappers/createPatientRequestMapper.js` | **新建请求体**组装（angular 模型 → OpenMRS patientprofile） | `mappers/createPatientRequestMapper.spec.js` |
| 组装 | `mappers/updatePatientRequestMapper.js` | **更新请求体**组装（含属性沿用旧值/void） | `mappers/updatePatientRequestMapper.spec.js` |
| 组装 | `mappers/openmrsPatientMapper.js` | **回填**：OpenMRS patientprofile → angular 模型（编辑/接诊加载用） | `mappers/openmrsPatientMapper.spec.js` |
| 模型 | `models/identifier.js` | 单个标识号：generate / map / 是否必填 / 清空 | `models/identifier.spec.js` |
| 模型 | `models/identifiers.js` | 标识号集合工厂：create（预选来源）/ mapIdentifiers（回填） | `models/identifiers.spec.js` |
| 模型 | `models/patient.js` / `patientConfig.js` | 患者模型 / 患者配置 | `models/patient.spec.js`、`models/patientConfig.spec.js` |
| 指令 | `directives/addressFields.js` | **自下而上**地址联动（选叶回填父、清子、strict 只读） | `directives/addressFields.spec.js` |
| 指令 | `directives/topDownAddressFields.js` | **自上而下**地址联动（额外做 uuid 解析回填、父值未填则子只读、按父 uuid 限定子联想） | `directives/topDownAddressFields.spec.js` |
| 指令 | `directives/extraPatientIdentifiers.js` | 额外标识号区块（仅包壳，逻辑在 `patientcommon.html` + 共用控制器） | （随 `patientCommonController.spec.js`） |
| 指令 | `directives/patientAction.js` | 保存后「下一步 / 开始就诊」按钮与转跳决策（`followUpAction`/`startVisit`） | `directives/patientAction.spec.js` |
| 指令 | `directives/patientRelationship.js` | 患者关系（**不在本文重点列表内**，仅顺带） | `directives/patientRelationshipController.spec.js` |
| 视图 | `views/newpatient.html` / `editpatient.html` / `patientcommon.html` | 新建/编辑页 + 共用表单片段 | — |
| 视图 | `views/addressFields.html` / `topDownAddressFields.html` / `patientIdentifier.html` | 地址 / 标识号片段 | — |
| 视图 | `views/customIdentifierConfirmation.html` | **跳号确认弹窗**（412 时弹） | — |
| 视图 | `views/visit.html` | 接诊页 | — |
| 共享 | `../common/domain/services/encounterService.js` | 接诊保存 / 查活动 encounter / getDigitized | `services/encounterService.spec.js`（注册下的 spec） |
| 共享 | `../common/domain/services/visitService.js` | 查活动就诊 / 结束就诊 / 就诊摘要 / 就诊类型 | — |

---

## 2. 路由与页面流转（ui-router）

定义在 `app.js`。`$urlRouterProvider.otherwise('/search')`，所有 state 的 `resolve.initialize` 都先跑 `initialization()`（见第 1 节）。

| state | URL | 视图 / 控制器 | 说明 |
|---|---|---|---|
| `search` | `/search` | `views/search.html` + **`SearchPatientController`** | 默认落地页。`reloadOnSearch:false`，靠 `$location.search()` 的 `$watch` 驱动搜索 |
| `newpatient` | `/patient/new` | `views/newpatient.html` + **`CreatePatientController`** | 新建 |
| `patient` | `/patient/:patientUuid` | abstract | 仅承载 `patientUuid`，下挂 edit/visit/printSticker |
| `patient.edit` | （`?serverError`） | `views/editpatient.html` + **`EditPatientController`** | 编辑；URL 上有 `serverError` 参数位用于回显服务端错误 |
| `patient.visit` | `/visit` | `views/visit.html` + **`VisitController`** | 接诊/就诊 |
| `patient.printSticker` | `/printSticker` | `notimplemented.html` | 占位未实现 |

**页面之间怎么串（真实动线）：**

```
                       搜索页 (search)
                          │
        ┌─────────────────┼───────────────────────────┐
   按号(searchById)   按姓名/地址(searchPatients)    结果行动作(doExtensionAction)
        │                 │                            │
  恰好1条→直接进edit   写入$location.search→$watch    按扩展配置 forward 到
  多条→列表            →重新搜索→出列表               edit 或 visit 等
  0条→“找不到患者”
                                                     新建页(newpatient)
                                                          │ create 成功
                                                          ▼
                                                   $state.go('patient.edit')   ← createPatientController.afterSave
                                                          │
                                                   patient.edit ──(下一步/开始就诊, patientAction)──▶ patient.visit
```

`.run()` 里两条横切行为（`app.js`）：
- **`$stateChangeStart`**：每次切换前 `messagingService.hideMessages("error")` —— 即**跳页会清掉上一页的错误提示**。
- **`$stateChangeSuccess`**：写审计日志；其中 `newpatient → patient.edit/patient.visit` 会额外记一条 `newpatient.save`（见 `getStates()`）。
- 启动时 `locationService.getVisitLocation(loginLocationUuid)` → `$rootScope.visitLocation`，接诊页判断「活动就诊是否属于当前登录地点」要用它。

---

## 3. 流程 A：搜索患者

控制器 `SearchPatientController`。两条入口：

**A1 按标识号 `searchById()`**（`searchPatientController.js:254`）
1. 先查权限 `isUserPrivilegedForSearch()`（view/edit/addVisits/deleteVisits 任一即可）；无权限 → 错误提示并中止（`:299`、`:311`）。
2. 把参数写进 `$location.search({registrationNumber, ...})`，再调 `patientService.search(undefined, identifier, ...)`。
3. **结果分支**（`:285`）：
   - 恰好 1 条 → `$location.url(searchByIdForwardUrl || "/patient/{{patientUuid}}")` → **直接进编辑页**。
   - 多条 → 渲染列表。
   - 0 条 → `noResultsMessage = 'REGISTRATION_LABEL_COULD_NOT_FIND_PATIENT'`。

**A2 按姓名 / 地址 / 自定义属性 / 项目属性 `searchPatients()`**（`searchPatientController.js:320`）
1. 同样先查权限。
2. 只把**非空**条件写进 `$location.search(queryParams)`；不直接发请求。
3. `$location.search()` 上挂了 `$watch`（`:248`）→ 触发 `searchBasedOnQueryParameters()` → `patientService.search(...)`（`s: "byIdOrNameOrVillage"`）。
4. 结果里的 `extraIdentifiers` / `customAttribute` / `addressFieldValue` / `patientProgramAttributeValue` 都是后端返回的 **JSON 字符串**，由 `mapExtraIdentifiers` / `mapCustomAttributesSearchResults` / `mapAddressAttributesSearchResults` / `mapProgramAttributesSearchResults` 解析（`:104`–`:150`）。**改搜索结果列时这几处要一起改**。
5. 翻页 `nextPage()`（`:355`）用 `$scope.results.length` 当 offset 追加。

**结果行动作 `doExtensionAction(extension)`**（`:379`）：按扩展配置 `extension.url` 转跳（如进编辑或接诊）；`Print` 且 `launch=dialog` 时走隐藏 iframe 打印。

> 请求端点：`patientService.search` → `patientServiceStrategy.search` → `GET {bahmniCommonsSearchUrl}/patient`，**带 `identifier` 参数时改走 `/patient/lucene`**（`defaultPatientServiceStrategy.js:17`）。

---

## 4. 流程 B：新建患者

控制器 `CreatePatientController`（+ 共用 `PatientCommonController`）。

**B1 进页面预填（哪些值被「沿用」）**（`createPatientController.js`）
- `patient.create()` 起一个空模型。
- `prepopulateDefaultsInFields()`（`:33`）：按 app 配置 `patientInformation.defaults` 预填人员属性——支持 concept（按 `fullySpecifiedName` 找答案）、`AttributableDate`（值为 `"today"` 时填今天）、普通值。
- `prepopulateFields()`（`:118`）：按配置 `prepopulateFields` 把**登录地点 `loggedInLocation` 的地址字段**填进 `patient.address`（即「默认带出本机构所在地」）。
- `expandSectionsWithDefaultValue()`：有默认值的分组自动展开。
- 标识号集合由 `identifiers.create()` 生成（见第 5.1 节）。

**B2 点保存 `create()`**（`:206`）
1. `addNewRelationships()` 整理新增关系。
2. `Bahmni.Common.Util.ValidationUtil.validate(...)` 前端校验；**有错 → 逐条 `messagingService.showMessage('error', ...)` 并 `return $q.when({})`（不发请求、不跳页）**。
3. `spinner.forPromise(createPromise())` 包一层 loading，调 `patientService.create(patient, jumpAccepted)`。

**B3 组装与提交**
- 组装：`CreatePatientRequestMapper.mapFromPatient`（`createPatientRequestMapper.js`）把模型拼成 `{patient:{person:{names, addresses(_.pick allAddressFileds), birthdate, gender, attributes, dead/deathDate/causeOfDeath, ...}, identifiers, uuid}, relationships, image}`。
  - 标识号过滤：**保留「选了 identifierSource」或「填了 identifier」的**（`:20`），并带上 `identifierSourceUuid`/`identifierPrefix` 供后端自动生成。
  - 生日：有 `birthdate` 用之，否则用 `age` 倒推（`getBirthdate`）。
- 提交：`POST {baseOpenMRSRESTURL}/bahmnicore/patientprofile`，**header `Jump-Accepted: <jumpAccepted>`**（`defaultPatientServiceStrategy.js:48`）。

**B4 成功后**
- `copyPatientProfileDataToScope(response)`（`:161`）回写 uuid/name，置 `isNew`，并调 `$scope.actions.followUpAction(...)`（由 `patientAction` 指令提供，决定下一步）。
- `afterSave()`（`:223`）：提示 `REGISTRATION_LABEL_SAVED` 并 `$state.go('patient.edit', {patientUuid})` —— **新建成功后落到编辑页**。

**B5 两种「拦截/失败」**（`:172` createPatient 的 error 回调）
- **HTTP 412（跳号确认）**：后端认为录入的自定义号比序列里「下一个号」跳得太多。控制器把 `response.data` 映射成 `{sizeOfTheJump, identifierName}`，用 ngDialog 弹 `views/customIdentifierConfirmation.html`；**用户点「是」→ `createPatient(true)` 重新提交（这次 `Jump-Accepted: true`）**，点「否」→关闭、不保存。
- **重复标识号**：`response.isIdentifierDuplicate` 为真 → 记 `errorMessage`，spinner 结束后 `messagingService.showMessage("error", ...)`（`:216`）。
  > 注意：`isIdentifierDuplicate` **不是本模块设置的**，是公共 `httpErrorInterceptor`（`app.js` 依赖）在被拒响应上打的标。改重复号文案/行为要顺这条线找。

---

## 5. 流程 C：编辑患者

控制器 `EditPatientController`（+ 共用 `PatientCommonController`）。

**C1 进页面加载与回填**（`editPatientController.js:61` 的 IIFE）
- `patientService.get(uuid)` → `GET {openmrsUrl}/ws/rest/v1/patientprofile/{uuid}?v=full` → `openmrsPatientMapper.map(...)` 转成 angular 模型（`openmrsPatientMapper.js`）：回填姓名/生日/年龄/性别/地址(`preferredAddress`)/属性/关系/标识号（`identifiers.mapIdentifiers`）/死亡信息/照片 URL。
- `encounterService.getDigitized(uuid)` 判断是否已数字化。
- `patientService.getAllPatientIdentifiers(uuid)` → `GET {basePatientUrl}{uuid}/identifier?includeAll=true` → `$rootScope.patientIdentifiers`（共用控制器判断标识号是否已存在/作废要用）。
- `setReadOnlyFields()`（`:25`）：按配置 `readOnlyFields`，**只锁定那些「已经有值」的字段**（`$scope.readOnlyFields[x]=true`，模板用 `isReadOnly()`）。

**C2 点保存 `update()`**（`:82`）
1. `addNewRelationships()`：新增关系 **+ `deletedRelationships`** 一起提交（与新建不同，新建只发新增）。
2. 同样跑 `ValidationUtil.validate`；有错 → 提示并 `$q.when({})`。
3. `patientService.update(patient, openMRSPatient)`。

**C3 组装与提交**
- 组装：`UpdatePatientRequestMapper.mapFromPatient`（`updatePatientRequestMapper.js`）。关键差异（**容易改坏的「沿用旧值」逻辑**）：
  - `names[0].uuid` 沿用原值、`preferred:true`。
  - 标识号过滤：保留**有 `uuid` 或有 `identifier`** 的（`:47`），并带回各自 `uuid`。
  - 属性 `getMrsAttributes`（`:76`）：**遍历全部已配置属性类型**；若该类型在原患者上已有值，则**沿用原 `attribute.uuid`** 并按 `savedAttribute.attributeType.display` 取新值；空值（`""`/null/undefined/concept 清空）→ **`voided:true`**（即清空 = 作废而不是删字段）。
- 提交：`POST {baseOpenMRSRESTURL}/bahmnicore/patientprofile/{openMRSPatient.uuid}`。

**C4 成功 / 失败（注意这里的失败不是走 reject）**（`defaultPatientServiceStrategy.js:57`、`editPatientController.js:92`）
- strategy 的 `update` **即使后端报错也 `resolve(reason)`**（把失败当成功的 promise 兑现）。
- 因此控制器靠 `if (!patientProfileData.error)` 判断：**有 `.error` 就什么都不做**（不回填、不触发 `followUpAction`）；没有才 `successCallBack` + `followUpAction`。
- `afterSave()`（`:125`）：审计 + 提示已保存（停留在编辑页）。
- `patient.edit` 的 `?serverError` 参数（`app.js:72`）就是给这种服务端错误回显留的位。
> 改编辑保存的错误处理时记住：**它不会进 `.catch`**，错误信息在兑现值的 `.error` 里。

---

## 6. 流程 D：搜索后接诊 / 就诊（含已有就诊回填）

控制器 `VisitController`（`visitController.js`）。进入路径：编辑页或搜索结果 →「开始就诊 / 录就诊信息」（`patientAction` 决策，见第 7 节）→ `patient.visit`。

**D1 进页面加载与「已有就诊回填」**（页面底部 `:343` 一次性并发加载）
- `getPatient()`（`:27`）：`patientService.get` + `openmrsPatientMapper.map` 拿患者头信息。
- `getActiveEncounter()`（`:38`）：`encounterService.find({patientUuid, providerUuids, locationUuid, encounterTypeUuids:[REG]})` —— **找当前登录地点、当前 provider 的「注册 encounter(REG)」**，把返回的 `encounterUuid` 和 **`observations` 直接回填到表单**（即「同一次就诊的已录数据带出来继续编辑」）。
- `searchActiveVisitsPromise()`（`:132`）：`visitService.search({patient, includeInactive:false})` 过滤出 **location == `$rootScope.visitLocation`** 的活动就诊 → 决定 `vm.visitUuid`、`$scope.canCloseVisit`（要有 close/delete 权限且确有活动就诊）。
- `getAllForms()` + `getConceptSet()`：装配观察表单与概念集。

**D2 提交 `submit()`**（`:279`）= `validate()` → `save()` → `afterSave()`
- `validate()`（`:195`）三道关，任一不过都 `messagingService.showMessage('error', ...)` 并 reject（**不保存**）：
  1. `isObservationFormValid()`：表单组件自身校验。
  2. `contextChangeHandler.execute()`：上下文/字段校验（`REGISTRATION_LABEL_CORRECT_ERRORS`）。
  3. `mandatoryValidate()`：必填概念校验（`REGISTRATION_LABEL_ENTER_MANDATORY_FIELDS`，代码注释标了是 registration 页的临时实现）。
- `save()`（`:85`）：拼 `encounter`（patientUuid/locationUuid/encounterTypeUuid=REG/observations，经 `ObservationFilter` 过滤 + `addFormObservations` 合入表单观察），写 provider cookie，调 **`encounterService.create(encounter)`**（共享服务，端点在 `ui/app/common/domain/services/encounterService.js`，即 EMR encounter 创建接口），`spinner.forPromise` 包裹。
- `afterSave()`（`:262`）三选一转跳：配置了 `afterVisitSaveForwardUrl` → 跳之；否则若 `enableDashboardRedirect` 且本次要去 dashboard（`setDashboardRedirect()` 触发）→ 跳 `dashboardUrl`；否则 **reload 当前就诊页**。最后提示已保存。

**D3 关闭就诊**（`closeVisitIfDischarged()` `:150`）
- 先 `visitService.getVisitSummary(visitUuid)`：**已入院但未出院（`admissionDetails && !dischargeDetails`）→ 拒绝关闭**，提示 `REGISTRATION_VISIT_CANNOT_BE_CLOSED` 并记审计 `CLOSE_VISIT_FAILED`。
- 否则 `closeVisit()`：`$window.confirm` 二次确认 → `visitService.endVisit(visitUuid)`（`POST {endVisitUrl}?visitUuid=`）→ 回搜索页 + 审计 `CLOSE_VISIT`。

---

## 7. 横切规则（最容易「一改就带坏别的入口」的点）

### 7.1 标识号处理
- **集合生成 `identifiers.create()`**（`models/identifiers.js:14`）：遍历配置的 `identifierTypes` 各起一个 `Identifier`；**主标识号**预选来源 = 匹配 `preferences.identifierPrefix`（来自配置 `defaultIdentifierPrefix`）的来源，并带上 `hasOldIdentifier`；找不到就用第一个来源。
- **回填 `Identifier.map(saved)`**（`models/identifier.js:27`）：编辑/接诊加载时，把已存号的 `identifier/preferred/voided/uuid/registrationNumber` 灌回模型。
- **`generate()`**（`identifier.js:53`）：填了 `registrationNumber` → `identifier = prefix + registrationNumber`（无来源则就是号本身），`voided=false`；**清空了但原来有 `uuid` → `voided=true`（清空 = 作废）**。
- **是否必填 `isIdentifierRequired()`**（`identifier.js:44`）：勾了 Enter ID(`hasOldIdentifier`) 一定必填；否则「类型必填且不能自动生成」才必填。
- **跳号确认**：见第 4.B5（412 → `customIdentifierConfirmation.html` → `Jump-Accepted` 重发）。
- **自动生成端点**：`patientServiceStrategy.generateIdentifier` → `POST {openmrsUrl}/ws/rest/v1/idgen`（`defaultPatientServiceStrategy.js:73`）。
- **额外标识号 UI**：`directives/extraPatientIdentifiers.js`（仅壳）+ `views/patientIdentifier.html` + 共用控制器里的 `showOnlyCreateButton` / `showIdentifierVerificationButton` / `isDisabledAttribute`。

### 7.2 地址层级联动（两套指令，按配置二选一用在表单里）
共性（`addressFields.js` / `topDownAddressFields.js`）：
- 选中某级联想项 `addressFieldSelected()`：**把该项的所有上级 `parent.name` 自动回填**到 `$scope.address` 与 `$scope.selectedValue`。
- 改/清某级 `clearFields()`：**清掉它的所有下级**（`address[child]=null`）。
- `strictAutocompleteFromLevel`：从该级起（含其所有上级）标 `isStrictEntry`，strict 字段只能从联想里选。
- 编辑回填：`$watch('address')` 首次拿到地址后初始化 `selectedValue`（**只有 strict 字段保留值，非 strict 置 null**），随后注销 watch。

`topDownAddressFields.js`（自上而下）额外：
- `populateSelectedAddressUuids()`（`:42`）：加载时**逐级用 `addressHierarchyService.search` 解析每级的 uuid**（按父 uuid 串联），编辑回填时用。
- `isReadOnly()`（`:94`）：strict 字段在**父级没有合法值之前是只读的**（强制自上而下逐级选）。
- `getAddressEntryList()`（`:122`）：子级联想**带上父级 uuid 限定范围**（`parentUuid(field)`）。

> 联想查询端点：`addressHierarchyService.search` → `GET {openmrsUrl}/module/addresshierarchy/ajax/getPossibleAddressHierarchyEntriesWithParents.form`（`addressHierarchyService.js:21`）。
> **改地址行为时务必两套指令一起看**：很多 bug 是只改了 `addressFields` 没改 `topDownAddressFields`（或反之）。

### 7.3 第三方标识号来源回填（会覆盖人口学字段）
共用控制器 `patientCommonController.js`：
- `openIdentifierPopup()`（`:44`）：打开外部来源 iframe，监听 `postMessage`。
- `updateInfoFromExtSource(patient)`（`:118`）：匹配到外部标识号后，回填 `registrationNumber` 并 `generate()`，禁用配置的 `nonEditable` 属性，并**用外部数据覆盖**地址(`updatePatientAddress`)、姓名/性别/联系电话/生日(`changePatientDetails`)。还会按外部患者是否已存在跳到「已有患者」或「新建」页（`Bahmni.Registration.Constants.existingPatient/newPatient`）。
> 改姓名/地址/生日的赋值逻辑时，注意这条「外部来源覆盖」路径也会写这些字段。

### 7.4 未保存离开拦截
共用控制器：配置 `showSaveConfirmDialog` 打开时，**离开去 `/search` 或 `/patient/new`（或点首页链接）会被拦下**，弹 `common/ui-helper/views/saveConfirmation.html`：
- `$stateChangeStart` 监听（`:236`）拦 state 跳转；`onHomeNavigate`（`:224`）拦首页链接。
- 「不保存继续」`continueWithoutSaving()` 放行；否则留在原页。
- **接诊页 `patient.visit` 不拦**（`$state.current.name != "patient.visit"`）。

### 7.5 保存后的「下一步 / 开始就诊」决策
`directives/patientAction.js`（被新建/编辑页用作 `$scope.actions.followUpAction`）：根据配置的 `forwardUrls` / 扩展 / 是否有匹配的活动就诊类型，决定保存后是去配置 URL、去录就诊详情页(`enterVisitDetails`)、还是 `startVisit` 新建就诊再转跳。具体分支见其 spec（`patientAction.spec.js` 里 `forwardActionKey` / `submitSource` / `startVisit` 系列用例）。

### 7.6 校验与失败时的界面表现（统一约定）
- 所有保存/搜索都用 `spinner.forPromise(...)` 显示 loading 遮罩。
- 前端校验失败、必填未填、上下文校验失败、关闭就诊被拒、无搜索权限 → 一律 `messagingService.showMessage('error', <i18n key>)`，**中止操作、不跳页**。
- 切换 state 时自动清除上一屏的 error（`app.js` 的 `$stateChangeStart`）。
- 新建 412 → **弹确认框而不是错误条**；新建重复号 → 错误条；编辑服务端错误 → 兑现值 `.error`（见 5.C4）。

---

## 8. 测试对应表（行为 ↔ 现有 spec）

> 路径前缀统一为 `ui/test/unit/registration/`。下面给的是「这条行为现在被哪个 spec 的哪个 describe/it 覆盖」，方便照着补。

| 行为 / 规则 | 现有 spec（文件 → 用例） |
|---|---|
| 搜索：URL 参数驱动搜索、空参不搜、结果消息 | `controllers/searchPatientController.spec.js` → `On changing the search parameter in url`、`on then` |
| 搜索：按姓名/地址/本地名/项目属性写 URL | 同上 → `searchByVillageAndName`、`searchByProgramAttribute` |
| 搜索：按号 1 条进编辑、0 条提示、带 spinner | 同上 → `searchById`、`on success` |
| 新建：默认值预填（concept/日期/分组展开） | `controllers/createPatientController.spec.js` → `should populate default ...`、`should expand the section ...` |
| 新建：地址按登录地点预填 | 同上 → `should populate patient address levels` |
| 新建：成功创建并跳编辑页（含自定义号） | 同上 → `should create a patient and go to edit page`、`... with custom id ...` |
| 新建：**412 跳号确认**弹窗与「是/否」 | 同上 → `should open the pop up when the custom identifier is greater ...`、`should create patient when the user says yes ...`、`should not create patient when the user says no ...` |
| 新建：**重复号**错误提示 | 同上 → `should validate duplicate identifier entry in connect app and display error message` |
| 编辑：保存后设只读字段 / 分组展开（默认值&已存值） | `controllers/editPatientController.spec.js` → `should set read only fields after save`、`should expand the section ...` |
| 共用：未保存离开拦截（开关、不在第二页） | `controllers/patientCommonController.spec.js` → `confirmation popup ...` 三条 |
| 共用：死亡概念全局属性调用、caste 同步、birthTime 默认 | 同上 → `reason for death ...`、`caste same as last name ...`、`showBirthTime ...` |
| 共用：show/hide 分组规则（按年龄/选择项） | 同上 → `show or hide sections` |
| 共用：**第三方来源回填人口学** | 同上 → `extension point` → `should update registration page with demographics details from extension` |
| 接诊：初始化设置患者 | `controllers/visitController.spec.js` → `initialization` |
| 接诊：提交保存 + 按 `afterVisitSaveForwardUrl` 转跳 / reload / 写 provider cookie | 同上 → `submit` |
| 接诊：活动就诊判定（地点匹配） | 同上 → `close active visit` |
| 接诊：关闭就诊（确认/取消/未出院拒绝） | 同上 → `close visit` |
| 接诊：防重复提交 | 同上 → `should not call save twice ...` |
| 组装-新建：模型→OpenMRS、年龄↔生日、图片 | `mappers/createPatientRequestMapper.spec.js` |
| 组装-更新：concept 空值置 void、过滤空新标识号 | `mappers/updatePatientRequestMapper.spec.js` → `voided flag ...`、`map identifiers` |
| 回填：OpenMRS→模型（属性/生日/地址/标识号/关系/死亡） | `mappers/openmrsPatientMapper.spec.js` |
| 标识号：generate（清空作废/重填不作废）、清空、必填、来源、map | `models/identifier.spec.js` |
| 标识号集合：主号预选 prefix/hasOldIdentifier、额外号取首个 | `models/identifiers.spec.js` |
| 地址（自下而上）：选叶回填父、清子、strict 初始化 | `directives/addressFields.spec.js` |
| 地址（自上而下）：选叶回填父、清子清 uuid、按父 uuid 联想、父未填子只读、uuid 解析 | `directives/topDownAddressFields.spec.js` |
| 服务：search/create/get 端点、按名或号搜 | `services/patientService.spec.js` |
| 服务：strategy update | `services/defaultPatientServiceStrategy.spec.js` → `test Update()` |
| 服务：地址联想查询与结果映射 | `services/addressHierarchyService.spec.js` |
| 服务：encounter 创建/类型推断/voided 文件删除 | `services/encounterService.spec.js` |

### 已发现的测试薄弱点（建议优先补）
- **编辑保存「服务端错误（`.error`）路径」**：`editPatientController.spec.js` 当前主要覆盖只读/展开，未见对「strategy resolve(reason) + `.error` 分支」的断言（5.C4）。这是最容易回归出错的地方。
- **`defaultPatientServiceStrategy`** 只测了 `update`：**create 的 `Jump-Accepted` header、get 的 `?v=full`、search 在带 identifier 时切到 `/patient/lucene`** 都没有针对该文件的直接断言（端点行为目前只在 `patientService.spec.js` 间接覆盖）。
- **第三方来源覆盖地址/姓名/生日**：`patientCommonController.spec.js` 覆盖了「回填 demographics」，但 `updatePatientAddress` 的 `addressMap`、`isMiddleNameFieldPresent` 分支可补。
- **接诊 `validate()` 的三道关**：observation form / contextChange / 必填概念三种失败分支建议各补一条。

---

## 9. 改动 checklist（动手前后照着做）

| 你要改… | 先看 | 改完至少跑这些 spec |
|---|---|---|
| 新建的字段/默认值/提交体 | `createPatientController.js` + `createPatientRequestMapper.js` | `createPatientController.spec.js`、`createPatientRequestMapper.spec.js` |
| 编辑的回填/只读/提交体/属性 void | `editPatientController.js` + `updatePatientRequestMapper.js` + `openmrsPatientMapper.js` | 对应三个 spec |
| 标识号（必填/生成/前缀/作废/跳号） | `models/identifier.js`、`models/identifiers.js`、`createPatientController.js`（412） | `identifier.spec.js`、`identifiers.spec.js`、`createPatientController.spec.js` |
| 地址联动（任意一处） | **`addressFields.js` 和 `topDownAddressFields.js` 一起** + `addressHierarchyService.js` | 两个地址 spec + `addressHierarchyService.spec.js` |
| 搜索条件/结果列/翻页 | `searchPatientController.js`（含 4 个 map* 函数）+ `patientService.js` | `searchPatientController.spec.js`、`patientService.spec.js` |
| 接诊保存/校验/回填/关闭就诊 | `visitController.js` + 共享 `encounterService.js` / `visitService.js` | `visitController.spec.js`、`encounterService.spec.js` |
| 任意 REST 端点 | `constants.js` + `defaultPatientServiceStrategy.js` | `defaultPatientServiceStrategy.spec.js`、`patientService.spec.js` |
| 未保存离开/第三方来源/show-hide | `patientCommonController.js` | `patientCommonController.spec.js` |

跑测试：在 `ui/` 目录下按项目脚本执行（见根 `README.md` 的 `yarn ci`；单跑可用 karma 配置 `ui/test/`）。

---

## 10. 请求映射速查表（端点 ↔ 调用方 ↔ 用途）

| 端点（前缀见 `constants.js`） | 方法 | 调用方 | 用途 |
|---|---|---|---|
| `{bahmniCommonsSearchUrl}/patient`（带号→`/patient/lucene`） | GET | `defaultPatientServiceStrategy.search` | 患者搜索 |
| `{openmrsUrl}/ws/rest/v1/patientprofile/{uuid}?v=full` | GET | `defaultPatientServiceStrategy.get` | 读取患者（编辑/接诊加载） |
| `{baseOpenMRSRESTURL}/bahmnicore/patientprofile` | POST | `defaultPatientServiceStrategy.create` | **新建**（header `Jump-Accepted`） |
| `{baseOpenMRSRESTURL}/bahmnicore/patientprofile/{uuid}` | POST | `defaultPatientServiceStrategy.update` | **更新**（失败也 resolve，看 `.error`） |
| `{openmrsUrl}/ws/rest/v1/idgen` | POST | `defaultPatientServiceStrategy.generateIdentifier` | 自动生成标识号 |
| `{basePatientUrl}{uuid}/identifier?includeAll=true` | GET | `patientService.getAllPatientIdentifiers` | 取全部标识号（编辑） |
| `{baseOpenMRSRESTURL}/personimage/` | POST | `patientService.updateImage` | 更新患者照片 |
| `{openmrsUrl}/module/addresshierarchy/ajax/getPossibleAddressHierarchyEntriesWithParents.form` | GET | `addressHierarchyService.search` | 地址层级联想 |
| `{globalPropertyUrl}?property=concept.reasonForDeath` → concept 搜索 | GET | `patientCommonController.getDeathConcepts` | 死亡原因概念 |
| `encounterService` 端点（`ui/app/common/domain/services/encounterService.js`） | POST/GET | `visitController` / `editPatientController` | 接诊保存、查活动 encounter、getDigitized |
| `{endVisitUrl}?visitUuid=` / `{visitSummaryUrl}` / `{visitTypeUrl}` | POST/GET | `visitService` | 结束就诊 / 就诊摘要 / 就诊类型 |

> 常量值（`constants.js`）：`openmrsUrl = {host}/openmrs`；`baseOpenMRSRESTURL = {host}/openmrs/ws/rest/v1`；`basePatientUrl = {…}/v1/patient/`；`bahmniCommonsSearchUrl = {BAHMNI_COMMONS}/search`（见 `ui/app/common/constants.js`）。
