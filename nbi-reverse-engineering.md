# 小米澎湃 OS 4 / 3.3「小白条沉浸」(NBI) 逆向分析报告

> 逆向对象：`miui-services.jar`（system_server 侧，`com.android.nbi` 包，14 个类）+ `miui-framework.jar`（应用进程侧，`com.android.internal.policy` + `android.app`）；第 8 节为 HyperOS 3.3 对照，第 9 节为修订记录与证据边界
>
> 方法：baksmali 2.5.2 反汇编为 smali 后逐类精读（无混淆）；2026-12-27 修订使用归档的 `.analysis/nbi/*.jar` 与 jadx 1.5.1 单类反编译复核
>
> 产出：完整调用链、规则字段语义、与 HyperNavBar / HyperNavBarRules 适配文档的差异对照、按当前模块实现校正的版本适配结论
>
> 修订：2026-12-27（同步 3.1.0+ 规则挂载方案变更、修正默认值与契约确认状态、补充证据边界）

---

## 目录

1. [全景调用链](#一全景调用链)
2. [服务端（system_server）](#二服务端system_server)
3. [框架侧（应用进程）](#三框架侧应用进程)
4. [与 HyperNavBarRules 仓库字段对照](#四与hypernavbarules-仓库字段对照)
5. [关键结论与疑点](#五关键结论与疑点)
6. [常量与调试开关汇总](#六常量与调试开关汇总)
7. [附录：逆向涉及文件清单](#七附录逆向涉及文件清单)
8. [HyperOS 3.3（3.0.3XX）差异对照](#八hyperos-33-303xx差异对照)
9. [修订记录与证据边界](#九修订记录与证据边界)

---

## 一、全景调用链

```
┌─ system_server (miui-services.jar) ─────────────────────────────────────┐
│ MiuiNBIManagerService (SystemService, "miui_navigation_bar_immersive") │
│   ├─ $Inner (IMiuiNBI.Stub, Binder 服务端)                              │
│   │    ├─ getSystemNBIRules(pkg) → MiuiNBIController                    │
│   │    ├─ register/unregisterColorSamplingListener → CompositionSampling│
│   │    └─ 云控同步: SettingsCloudData ContentObserver + USER_SWITCHED    │
│   ├─ $Shell (adb shell 命令: list/enable/disable/...)                  │
│   └─ MiuiNBIController → MiuiNBIRule → MiuiParsingNBIRule (JSON/云控)   │
└─────────────────────────────────────────────────────────────────────────┘
        ▲ Binder (IMiuiNBI / MiuiNBIManagerStub)   ▲ SurfaceFlinger 区域采样
┌─ 应用进程 (miui-framework.jar) ─────────────────────────────────────────┐
│ ActivityThreadImpl.init → MiuiNBIManagerStub.init(context)              │
│ DecorViewImmersiveImpl (每 DecorView 一个, 生命周期转发)                  │
│   └─ NavigationBarImmersiveController (每窗口一个, 沉浸决策核心)          │
│        ├─ analyzeViewTree → 找 bottomTabMenuView / largeWebViewAtBottom │
│        ├─ handleCloudCustomRule → dialog/popup/activity 三层规则         │
│        ├─ 画 30×1 位图采样 → getNavZoneDominantColor                     │
│        └─ SF 区域采样 → ColorMathUtils 计算 → 设 PhoneWindow 导航栏颜色   │
└─────────────────────────────────────────────────────────────────────────┘
```

数据流：

```
云控 JSON (/data/system/cloudFeature_navigation_bar_immersive_rules_list.json)
   │ 或 本地 JSON (/system_ext/etc/nbi/navigation_bar_immersive_rules_list.json)
   ▼
MiuiParsingNBIRule 解析 → MiuiNBIRule (含 ActivityRule / ViewRule)
   ▼
MiuiNBIController (system_server 内存规则)
   ▼ Binder: getSystemNBIRules(pkg) → Bundle{enable, versionCode, activityRules JSON}
MiuiNBIManagerImpl (应用进程, 实现 MiuiNBIManagerStub)
   ├─ allowSystemOverride (manifest 属性) / 手势设置缓存 / disableVersionCode 判定
   ▼ getActivityRuleInfo → ActivityRuleInfo (7 张 Map，含 viewRulesMap)
NavigationBarImmersiveController (每窗口实例)
   ▼ 视图树分析 + 规则分发 + 颜色采样 (位图 / SF)
DecorViewImmersiveImpl → PhoneWindow.mNavigationBarColor → 渲染
```

---

## 二、服务端（system_server）

### 1. MiuiNBIManagerService

- `SERVICE_NAME = "miui_navigation_bar_immersive"`，标准 `SystemService`。
- 提供静态字段 `isEnableNBIAllApp`（默认 `false`）全局开关（2026-12-27 复核：字段而非方法）。
- 启动时创建 `$Inner`（Binder 服务端，`IMiuiNBI.Stub`）与 `$Shell`（shell 命令）。

### 2. MiuiNBIManagerService$Inner（IMiuiNBI.Stub，Binder 服务端）

- **`getSystemNBIRules(pkgName)`**：空包名返回 null；否则委托 `MiuiNBIController.getSystemNBIRules(pkg)`；返回的 Bundle 为空也转 null。
- **`registerColorSamplingListener(IBinder listener, int displayId, int[] samplingPixels, SamplingListenerArgs args)`**：直接静态转发 `CompositionSamplingListener.registerPixelColorListener`。
  - **关键结论：SF 区域采样本质是系统合成器（SurfaceFlinger）层能力，NBI 服务只是透传通道。**
- **`unregisterColorSamplingListener(IBinder)`**：转发 `CompositionSamplingListener.unregisterPixelColorListener`。
- **云控同步机制**：
  - 注册 `MiuiSettings.SettingsCloudData.getCloudDataNotifyUri()` 的 ContentObserver（`$Inner$3`，跑在 MiuiBgThread）。
  - 注册 `android.intent.action.USER_SWITCHED` 广播接收器（`$Inner$1`）。
  - 触发后 `applyNewNBIConfig()` → `MiuiNBIController.updateNBIFromCloud()`。
- **内部线程**：`ConfigHandlerThread`（云控加载，`MSG_LOAD_NBI_CLOUD_CONFIG_DATA = 1`）、MiuiBgThread（`MSG_USER_SWITCH = 2`）。
- `onShellCommand` 将 shell 命令转发给 `$Shell`。

### 3. MiuiNBIManagerService$Shell（adb shell 命令）

权限校验：**仅 uid 2000（shell）或 0（root）** 可执行。

| 命令 | 作用 |
|---|---|
| `list [PACKAGE]` | 列出规则状态（空参 = 列出全部） |
| `enable <PACKAGE>` | 开启 NBI（提示重启应用生效） |
| `disable <PACKAGE>` | 关闭 NBI |
| `disableVersionCode <PACKAGE> <version>` | 设置禁用版本阈值 |
| `activityRule <PACKAGE> <rule>` | 设置 Activity 规则（经 `MiuiNBIController.parseActivityRule`） |
| `update <PACKAGE> <RULE::PARAM>` | 更新规则；无参数时 = 重新加载云控 xml |
| `current-version` | 输出当前云控版本 |
| `dump-rule [PACKAGE]` | dump 规则 |
| `help` | 帮助 |

### 4. MiuiNBIController（规则引擎）

- 持有 `mNBIRules`（生效规则）与 `mCloudNBIRules`（云控规则）。
- **`getSystemNBIRules(pkg)`** → `Bundle{ enable, versionCode(=disableVersionCode), activityRules(JSON 字符串) }`；`versionCode` 为字符串，无阈值时为空串（复核 `MiuiNBIController.getSystemNBIRules` 确认）。
- `updateNBIFromCloud()` / `loadCloudNBIData()`：云控加载入口。
- `isNBICloudConfigUpdate`：按模块名 `navigation_bar_immersive_application_config_new` 的 dataVersion 与 `mLastCloudConfigVersion` 比较。
- `updateNBIRule(pkg, "RULE::PARAM", pw)`：按 `::` 分割的 shell 更新入口。
- `setEnableNavigationBarImmersive(pkg, Boolean)`、`dumpRule(pw, pkg)`、`currentCloudControlVersion(pw)`、`parseActivityRule(String) → Map`。

### 5. MiuiNBIRule 数据模型（与规则 JSON 一一对应）

```
MiuiNBIRule
├─ mPackageName
├─ mEnableNavigationBarImmersive (默认 false)
├─ mDisableVersionCode (Long)
└─ mActivityRules: Map<String, ActivityRule>   (key = Activity 类名)
   ActivityRule
   ├─ mode / color(Integer) / sfSamplingMode
   ├─ dialogMode / popupMode / appNavColorDisabled
   └─ viewRules: List<ViewRule>  (viewName / id)
```

> **默认值（2026-12-27 复核）**：归档的 OS 4 `miui-services.jar` 中，`ActivityRule` 的 `dialogMode` / `popupMode` / `appNavColorDisabled` 为无显式初始化的 `int` 字段（Java 默认 `0`），解析代码 `parseActivityRule` 的 `optInt` 缺省值均为 `0`（`parseNBIRulesFromJSON` 的 jadx 输出存在控制流还原问题，但 `optInt(..., 0)` 指令可见，见第 9 节 9.2）；HyperOS 3.3 解析默认值为 `1`（原始对照结论，见 8.2）。HyperNavBar 模块 `RuleConverter` 生成规则时会显式写出 `dialogMode` / `popupMode`（缺省按 1）与 `appNavColorDisabled`（缺省 0），因此不受 4.0 解析默认值 `0` 影响。

### 6. MiuiParsingNBIRule（JSON 解析 + 云控/本地选择）

- **云控文件**：`/data/system/cloudFeature_navigation_bar_immersive_rules_list.json`（写入权限 0x1b0 = 660）
- **本地文件**：`/system_ext/etc/nbi/navigation_bar_immersive_rules_list.json`
- **选择逻辑**：`hasCloud && cloudVersion >= localVersion` → 用云控，否则用本地。
- **JSON 键名全集**：`NBIRules / modifyApps / activityRules / modules / dataVersion / iD / enable / enable31 / mode / color / sf_sampling_mode / dialogMode / popupMode / appNavColorDisabled / disableVersionCode / viewRules`。
- **enable 与 enable31 取 OR**（任一为 true 即启用）。
- 控制模块名：`navigation_bar_immersive_application_config_new`。

---

## 三、框架侧（应用进程）

### 7. ActivityThreadImpl（进程初始化入口）

在「Miui Feature Init」中（`handleBindApplication` 流程内）：

```
MiuiNBIManager.IS_NBI_ENABLE == true
&& SystemProperties.getBoolean("persist.navcolor.enable", true)
&& !ActivityThread.isSystem()
&& ComputilityLevel.getComputilityLevel() >= ComputilityLevel.NORMAL
  → MiuiNBIManagerStub.getInstance().init(context)
```

异常被捕获，仅打 W 日志 "NBI preInit failed"。

### 8. MiuiNBIManagerImpl（实现 com.miui.nbi.MiuiNBIManagerStub）

- **`init(context)`**：`MiuiNBIManager.getDefault().getSystemNBIRules(pkgName)`（Binder 到 system_server）→ 解析规则；监听全局设置 `force_fsg_nav_bar` / `hide_gesture_line`（静态缓存：`isFullScreenGestureNavCached()` / `isHideGestureLineCached()` / `refreshGestureStateFromSettings(ContentResolver)`）。
- **`getActivityRuleInfo(context)`** → `ActivityRuleInfo`（7 张 Map：ruleType / color / dialog / popup / sf / appNavColorDisabled / `viewRulesMap`（`Map<String, List<ViewRule>>`）；2026-12-27 复核 `com.miui.nbi.MiuiNBIManagerStub$ActivityRuleInfo` 确认）→ 传给 NavigationBarImmersiveController 构造函数。
- **`allowSystemOverride`**：读 manifest 属性 `android.window.PROPERTY_NAV_IMMERSIVE_ALLOW_SYSTEM_OVERRIDE`，为 **false 时禁用系统 NBI 覆盖**。
- **disableVersionCode 判定**：`当前版本 <= disableVersionCode` → 禁用 NBI。
- `registerColorSamplingListener` / `unregisterColorSamplingListener` 转发至 `IMiuiNBI`（system_server）。

### 9. NavigationBarImmersiveController（核心引擎，6514 行，已全文精读）

#### 9.1 构造函数

- 接收 `(DecorView, Context, windowType, windowingMode, ActivityRuleInfo)`。
- 从 ActivityRuleInfo 取规则查找表存入字段：`findValueForActivity` 使用 6 个 ruleType 对应的 Map（见常量表），另含 `viewRulesMap`（见 3.8 与第 9 节 9.1）。
- 创建 **30×1 ARGB_8888 位图 + Canvas**（`BITMAP_SAMPLE_WIDTH=30`、`BITMAP_SAMPLE_HEIGHT=1`、`BITMAP_NAVZONE_OFFSET=2`）。
- 记录 `mBarOriginColor`（窗口原始导航栏颜色）。
- `mCompatScale` 来自 `ActivityThreadStub.get().getMiuiSizeCompatScale(1.0f)`（MIUI 尺寸兼容缩放）。

#### 9.2 规则类型常量（findValueForActivity 的 packed-switch 0..5）

| 值 | 常量 | 对应 Map | 用途 |
|---|---|---|---|
| 0 | `RULE_TYPE_MODE` | mActivityRuleTypeMap | Activity 主模式 |
| 1 | `RULE_TYPE_COLOR` | mActivityRuleColorMap | 自定义导航栏颜色 |
| 2 | `RULE_TYPE_DIALOG` | mDialogRuleTypeMap | 对话框模式 |
| 3 | `RULE_TYPE_POPUP` | mPopupRuleTypeMap | Popup 模式 |
| 4 | `RULE_TYPE_SF` | mSfRuleTypeMap | SF 采样模式 |
| 5 | `RULE_APP_NAV_COLOR_DISABLED` | mAppNavColorDisabledMap | 禁用应用自定义导航栏颜色 |

#### 9.3 取值语义（CLOUD_CUSTOM_* 常量）

**Activity 主模式（mode）**：

| 值 | 常量 | 行为 |
|---|---|---|
| -1 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_DEFAULT` | 无云规则 → 走代码逻辑 |
| 0 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_DISABLE` | 禁用沉浸 |
| 1 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_FILL_NAVIGATION_BAR_COLOR` | 填色（自定义 color 或采样） |
| 2 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_E2E` | 强制沉浸（edge-to-edge） |

**SF 采样模式（sf_sampling_mode）**：

| 值 | 常量 | 行为 |
|---|---|---|
| -1 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_SF_DISABLE_SF_SAMPLING` | 禁用 SF 采样（返回 flag 4） |
| 0 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_SF_DEFAULT` | 默认（无强制） |
| 1 | `CLOUD_CUSTOM_ACTIVITY_RULE_TYPE_SF_FORCE_SF_SAMPLING` | 强制 SF 采样（返回 flag 2） |

**浮动窗口（dialog/popup）模式**：

| 值 | 常量 | 行为 |
|---|---|---|
| 0 | `CLOUD_CUSTOM_FLOATING_RULE_TYPE_DISABLE` | 禁用 |
| 1 | `CLOUD_CUSTOM_FLOATING_RULE_TYPE_DEFAULT` | 默认（位图采样） |
| 2 | `CLOUD_CUSTOM_FLOATING_RULE_TYPE_SF` | SF 采样 |
| 3 | `CLOUD_CUSTOM_FLOATING_RULE_TYPE_DISABLE_FLOATING_DEFAULT` | 禁用浮动默认（走 SF） |
| 4 | `CLOUD_CUSTOM_FLOATING_RULE_TYPE_DISABLE_FLOATING_SF` | 禁用浮动 SF |

**颜色来源（src）**：`1 = COLOR_SRC_VIEW`（视图采样）、`2 = COLOR_SRC_SF`（SF 采样）、`3 = COLOR_SRC_SYSTEM_DEFAULT`。

#### 9.4 主流程 `startFindAndUpdateNavigationBarColor(popupInvoked)`

1. **前置过滤**（任一命中即跳过）：
   - `mWindowingMode != 1`（非全屏）；
   - `!isFullScreenGestureNavCached()`（非手势导航）**或** `isHideGestureLineCached()`（手势线隐藏）；
   - `isNavBarHidden()`：sysUiVisibility 含 0x2（SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION）或 0x200（SYSTEM_UI_FLAG_HIDE_NAVIGATION）、WindowInsetsController requestedVisibleTypes 不含 navigationBars、`mDecorFitsSystemWindows == false`。
2. **`analyzeViewTree()`** → `ViewAnalysisResult`：
   - `mMinBottomViewBottom = 0.9 * decorView.getHeight()`；
   - DFS 遍历视图树，寻找**合法底部视图**（`bottomTabMenuView`，`ApplicationBottomViewCheckUtil.isValidBottomView`）与**底部大 WebView**（`largeWebViewAtBottom`，`isValidWebView`）；
   - 子视图倒序优先，找到即停止。
3. **`handleCloudCustomRule(popupInvoked)`**（仅当 `DEBUG_ENABLE_CLOUD_CONFIG` = `persist.navcolor.cloud` = true）：
   - 查 `appNavColorDisabled`（ruleType 5）→ 设 `mAppNavColorDisabled`；
   - **dialog**：`mWindowType == 2` 时按 dialogMode 处理：
     - dialogMode==0 → 直接跳过；
     - `notNeedDialogImmersive()`（初始导航栏已隐藏或高度为 0）→ 跳过；
     - 非浮窗 → `updateDialogNavBarColor(dialogMode)`；
     - 浮窗且宽度全屏：全屏高 → 直接沉浸；底部对话框 → 按 `SOFT_INPUT_ADJUST_PAN` 情况调整窗口高度（补偿导航栏高度）并 `setDialogImmersive(true)`；
     - `updateDialogNavBarColor`：dialogMode 1/3 → 位图采样；2/4 → SF 采样。
   - **popup**：`popupMode != 0` 且 `mPopupWindow != null` → 延迟 16ms 执行 popup 颜色采样任务（全宽 + 贴底才采样）；
   - **activity**：`handleSfCloudRule(activity)` 优先：
     - sf_sampling_mode==1 → 返回 flag 2（SF 采样）；
     - sf_sampling_mode==-1 → 返回 flag 4（禁 SF）；
     - 否则 mode 分发：0 → DISABLED；1 → `findValueForActivity(RULE_TYPE_COLOR)` 得自定义色，有色则 `updateNavigationBarColor(true, color)`，否则 `updateNavigationBarColor(false, -1)`（采样）；2 → `setNavigationBarForceImmersive()`。
4. 云规则未完全命中（`flag & 1 == 0`）→ **`updateNavigationBarTarget(viewResult, flag)`**：
   - `flag & 2` → `enableSFSampling()`；
   - 有 `bottomTabMenuView`：
     - 关闭 SF 采样；
     - SnackBar → 跳过；
     - 设为 `mBottomViewTarget`；alpha>0 且带背景 → 只画目标视图，否则加 OnLayoutChangeListener 并全树采样；
     - `updateNavigationBarColor(false, -1)`（位图采样）。
   - 无 bottomTabMenuView：
     - 无 WebView → `setNavigationBarForceImmersive()`（E2E）+ 关 SF；
     - 有 WebView 且 `flag & 4 == 0` → `enableSFSampling()`。

#### 9.5 颜色计算与设置

- **`updateNavigationBarColor(hasCustomColor, customColor)`**：
  - hasCustomColor → 用自定义色；
  - 否则 `getNavZoneDominantColor()`：
    - 有 `mBottomViewTarget`（alpha>0 且有背景）→ 只画目标视图；
    - 有 `mLargeWebViewTarget` → 画 WebView（`getBrightness`：透明→白；HSV 亮度 >0.25→白，否则黑）；
    - 否则画 `DecorView.mContentRoot`；
    - 画到 30×1 位图的导航栏行（y 平移 = `-(height-1)+2`），`getDominantColor()` 取 `pixel(0x1d, 0)`；
  - 采样结果为透明（0）且非自定义色：windowType==2 → 用窗口当前导航栏颜色；否则 500ms 后重试一次（`mHasRetriedColorUpdate`），仍失败用 0。
- **`setNavigationBarColorFromImmersive(color, src)`**：
  - `PhoneWindow.addFlags(0x80000000)`（FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS）；
  - 直接写 `PhoneWindow.mNavigationBarColor` 与 `mImmersiveNavigationBarColor`，置 `mHasForcedColor = true`；
  - 浮动 activity → `setDialogImmersive(true)`；
  - 若处于强制沉浸 → 取消 force、`dispatchApplyInsets`、`setNotifyDrawForImmersive(false)`；
  - `WindowInsetsController.setSystemBarsAppearance(0, 0x200)`（清除 APPEARANCE_LIGHT_NAVIGATION_BARS）；
  - `DecorView.updateColorViews(null, false)`。

#### 9.6 SF 区域采样（SurfaceFlinger）

- `enableSFSampling()` → `registerSFSamplingListener()`：
  - 获取 WindowMetrics；无 Activity/ComponentName 则失败返回；
  - 采样点计算：`marginX = SF_SAMPLING_MARGIN_RATIO(默认2) / 1000 * width`；`xInterval = (width - 2*marginX) / (SF_SAMPLING_POINTS_NUM(默认10) - 1)`；`y = height - (SF_SAMPLING_OFFSET_Y + navbarHeight)`；
  - 采样点数组（x,y,x+1,y+1 四元组格式）；
  - `SamplingListenerArgs{ tag="NavBar", prio=300(0x12c), miCompatScale, activityName }`；
  - `MiuiNBIManagerStub.getInstance().registerColorSamplingListener(binder, 0, rectsArr, args)` → system_server → SurfaceFlinger。
- 回调 **`handleSFColorCollected([I agbrColors)`**：
  - 仅全屏窗口（windowingMode==1）接受；
  - ABGR → ARGB（`ColorMathUtils.abgrToArgb`）；
  - `calculateBarColor()`：众数判定 → `recognizeBackground`（首尾相似则简单混合）→ 灰度频率（`MIN_GREY_FREQUENCY_PERCENT` 30%）→ 主色频率（`MIN_FREQUENCY_PERCENT` 70%）→ 方差 < `MAX_BLEND_COLOR_VARIANCE`(2000) 时 `blendColors`，否则分段灰度（`NUM_GREY_SCALE_LEVEL`=3，luma 法）；
  - 与 `mLastSFSampledColor` 相同则丢弃；按 `MIN_REFRESH_COLOR_PERIOD`（默认 10ms）节流；
  - `refreshSampledBarColor()` → `setNavigationBarColorFromImmersive(value, COLOR_SRC_SF=2)`。

#### 9.7 匹配逻辑（findValueForActivity / matchesWildcard）

- 按 ruleType 选 Map；先精确 key 匹配；未命中则遍历 entry 用 `matchesWildcard`（`.` → `\.`，`*` → `.*` 的正则）；仍未命中则查 `"*"` 通配键兜底。

#### 9.8 其他

- `isNavBarHidden()` / `hasLayoutHideNavFlag()`（0x200 HIDE_NAVIGATION）；
- `onDetachedFromWindow`：回收位图、注销 SF 监听、清理 popup 资源；
- `onPopupInvoked`：记录原始颜色、触发 popup 流程；`onPopupDismiss`：恢复原始颜色（非强制沉浸时）；
- UT 接口：`calculateBarColorForUT`、`traverseFindTargetViewsDFSForUT`。

### 10. DecorViewImmersiveImpl（生命周期桥接，948 行已全文精读）

- 实现 `DecorViewImmersiveStub`，每 DecorView 一个实例，字段：`mDialogImmersive`、`mNavigationBarImmersiveController`、`mNotifyDrawForImmersive`。
- **`onAttachedToWindow(decorView, context)` 准入条件链**（任一不满足即跳过）：
  1. `MiuiNBIManagerStub.getInstance().isNBIEnable(context)`；
  2. PhoneWindow 存在；
  3. 父 ViewRootImpl 存在；
  4. 主线程；
  5. `!PhoneWindow.mEdgeToEdgeEnforced`（**应用自设强制 E2E 则跳过**）；
  6. `isThirdPartApp(info)`：uid appId >= 10000 且非 FLAG_SYSTEM（系统应用跳过，仅打日志不阻止）；
  7. `!isVirtualDisplay(context)`：显示名不在黑名单 `com.miui.carlink / com.baidu.BaiduMap / com.xiaomi.mirror / com.xiaomi.ucar.minimap / com.miui.car.launcher`（车机/投屏场景）；
  8. `windowType ∈ [1, 99]` 且 ≠ 3；
  9. 满足 → `MiuiNBIManagerImpl.refreshGestureStateFromSettings()` + `new NavigationBarImmersiveController(decorView, context, windowType, windowingMode, getActivityRuleInfo(context))`。
- 其余方法全部转发：`onPreDraw / onLayout / onActive / onApplyWindowInsets / onWindowFocusChanged / onConfigurationChanged / onDetachedFromWindow（回收位图 + 注销 SF + 清 popup + 置空控制器）/ onPopupInvoked / onPopupDismiss / setForceImmersiveNavBar / getNavigationBarColor / isForceImmersive / isAppNavColorDisabled（= mAppNavColorDisabled || mSFSamplingRegistered || mHasForcedColor）/ isDialogImmersive / setDialogImmersive / setNotifyDrawForImmersive / shouldNotifyDrawForImmersive`。

---

## 四、与 HyperNavBarRules 仓库字段对照

| 规则 JSON 字段 | 逆向语义 | 适配文档对照 | 一致性 |
|---|---|---|---|
| `mode` | 0=禁用、1=填色/采样、2=强制沉浸 | 一致 | ✅ |
| `color` | mode=1 时的固定导航栏颜色（Integer，缺省走采样） | — | ✅ |
| `sf_sampling_mode` | -1=禁 SF 采样、0=默认、1=强制 SF 采样 | — | ✅ |
| `dialogMode` / `popupMode` | 0=禁用、1=默认视图采样、2=SF 采样、3/4=浮动变体；**缺省解析值：3.3=1，4.0=0**（见 8.2） | 规则格式视为默认 1，HyperNavBar / 规则仓库生成时显式写出 | ✅（生成时补齐） |
| `appNavColorDisabled` | 1=禁用应用自定义导航栏颜色 | 一致 | ✅ |
| `viewRules` | 视图名/id 白名单；解析后经 `ActivityRuleInfo.viewRulesMap` 传给控制器，控制器内具体消费路径本次未复核（见 3.8 及第 9 节 9.2） | HyperNavBarRules `document.md` 已同步为「传入控制器、消费逻辑未确认」 | ⚠️ 未复核 |
| `enable` / `enable31` | **取 OR**（`enable`、`enable31` 任一为 true 即启用） | HyperNavBar `docs/tutorial.md` 与 HyperNavBarRules `document.md` 均已写 OR | ✅ |
| **`disableVersionCode`** | **当前版本 ≤ 阈值 → 禁用 NBI**（即"低版本禁用、高于阈值的版本才生效"） | HyperNavBar `docs/tutorial.md` / `docs/features.md` 与 HyperNavBarRules `document.md` 均为 `≤` | ✅ |

---

## 五、关键结论与疑点

1. **disableVersionCode 语义（已与适配文档对齐）**：
   - 代码：`应用版本 <= disableVersionCode` → 禁用 NBI（即低于或等于阈值的应用版本不启用规则，版本号高于阈值才生效）。
   - 早期适配文档曾写作 `应用版本号 >= disableVersionCode` 时禁用（方向相反），现已统一修正为 `≤`：HyperNavBar `docs/tutorial.md`、`docs/features.md` 与 HyperNavBarRules `document.md` 均为 `≤`；规则仓库脚本仅透传该字段，不做方向转换。
2. **NBI 的硬前置条件**：
   - 手势导航开启（`force_fsg_nav_bar` = true）且手势线未隐藏（`hide_gesture_line` = false）；
   - 全屏窗口（windowingMode == 1）；
   - 三键导航 / 隐藏手势线 / 分屏窗口下 NBI 全部跳过。
3. **应用可自禁**：
   - manifest 属性 `android.window.PROPERTY_NAV_IMMERSIVE_ALLOW_SYSTEM_OVERRIDE = false`；
   - 应用自设 edge-to-edge（`mEdgeToEdgeEnforced`）。
4. **SF 采样是"系统合成器级"能力**：经 `CompositionSamplingListener` 注册到 SurfaceFlinger，按 10 个采样点周期回传颜色——这是"跟随内容变色"（视频/WebView 底部）的实现基础；本地位图采样（30×1 位图）是兜底路径。2026-12-27 复核：`android.view.CompositionSamplingListener` 的 `registerPixelColorListener(IBinder, int, int[], SamplingListenerArgs)` / `unregisterPixelColorListener(IBinder)` 为 MIUI 像素取色扩展，直接走 native 注册与回调（见第 9 节 9.1）。
5. **`com.miui.nbi` 契约已在归档样本中核验**：`IMiuiNBI` / `MiuiNBIManager` / `MiuiNBIManagerStub`（含 `ActivityRuleInfo`、`ViewRule`）位于归档 `.analysis/nbi/framework.jar` 的 `classes6.dex`；`android.view.CompositionSamplingListener` 位于同 jar `classes4.dex`，`android.gui.SamplingListenerArgs` 位于 `classes2.dex`。`miui-framework.jar` 侧的 `NavigationBarImmersiveController` 等实现类与 `ColorMathUtils` / `ApplicationBottomViewCheckUtil` / `ViewAnalysisResult` 未归档，仍沿用原始反汇编结论或调用侧推断（见第 9 节 9.1、9.2）。
6. **云控优先**：`/data/system/cloudFeature_...json` 与本地 `/system_ext/etc/nbi/...json` 按版本比较择优加载；shell `update` 命令可强制刷新。
7. **规则数据在进程内缓存**：`getSystemNBIRules` 仅在应用进程初始化（ActivityThreadImpl Miui Feature Init）时拉取一次；shell enable/disable 提示"重启应用生效"与此一致。

---

## 六、常量与调试开关汇总

### 6.1 系统属性（persist.navcolor.*，全部可在运行时调节）

| 属性 | 默认值 | 作用 |
|---|---|---|
| `persist.navcolor.enable` | true | NBI 总开关（框架层） |
| `persist.navcolor.cloud` | true | 云规则开关 |
| `persist.navcolor.sf_sampling` | true | SF 采样开关 |
| `persist.navcolor.sf_sampling_points_num` | 10 | SF 采样点数 |
| `persist.navcolor.sf_sampling_margin` | 2 | 采样边距比例（‰） |
| `persist.navcolor.sf_sampling_offset_y` | 2 | 采样行偏移（px） |
| `persist.navcolor.min_sf_sampling_period` | 10 | SF 采样最小周期（ms） |
| `persist.navcolor.min_refresh_color_period` | 10 | 颜色刷新最小周期（ms） |
| `persist.navcolor.min_frequency_percent` | 70 | 主色判定频率阈值（%） |
| `persist.navcolor.min_grey_frequency_percent` | 30 | 灰度判定频率阈值（%） |
| `persist.navcolor.max_blend_color_variance` | 2000 | 混合色方差阈值 |
| `persist.navcolor.grey_scale_method` | "luma" | 灰度计算方法 |
| `persist.navcolor.num_grey_scale_level` | 3 | 灰度分段数 |
| `persist.navcolor.trace` / `viewcheck` / `viewfind` / `debug.draw_view_tree` / `sf_color` | false | 调试日志开关 |

> 另：`persist.miui.nbi_enable`（默认 `true`）对应 `com.miui.nbi.MiuiNBIManager.IS_NBI_ENABLE`（框架侧桩开关）——为 `false` 时 `MiuiNBIManagerStub.sInstance` 退回空实现（2026-12-27 复核，见第 9 节 9.1）。

### 6.2 位图采样常量

| 常量 | 值 | 含义 |
|---|---|---|
| `BITMAP_SAMPLE_WIDTH` | 30 | 采样位图宽（px） |
| `BITMAP_SAMPLE_HEIGHT` | 1 | 采样位图高（px） |
| `BITMAP_NAVZONE_OFFSET` | 2 | 导航栏区域偏移（px） |
| `BACKGROUND_COLOR_STATE_NULL` | -1 | 背景色状态：空 |
| `BACKGROUND_COLOR_STATE_TRANSLUCENT` | 0 | 背景色状态：透明 |
| `BACKGROUND_COLOR_STATE_NOT_FOUND` | 1 | 背景色状态：未找到 |

### 6.3 窗口/系统标志

| 值 | 含义 |
|---|---|
| `0x80000000` | FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS（窗口自绘系统栏背景） |
| `0x200` | SYSTEM_UI_FLAG_HIDE_NAVIGATION / APPEARANCE_LIGHT_NAVIGATION_BARS |
| `0x2` | SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION |

---

## 七、附录：逆向涉及文件清单

### services（system_server，`miui-services.jar` → classes.dex → 6,918 个 smali）

| 文件 | 内容 |
|---|---|
| `com/android/nbi/MiuiNBIManagerService.smali` | SystemService 入口（SERVICE_NAME = "miui_navigation_bar_immersive"） |
| `com/android/nbi/MiuiNBIManagerService$Inner.smali` | Binder 服务端（IMiuiNBI.Stub）：getSystemNBIRules / 采样注册 / 云控同步 |
| `com/android/nbi/MiuiNBIManagerService$Shell.smali` | shell 命令（list/enable/disable/disableVersionCode/activityRule/update/...） |
| `com/android/nbi/MiuiNBIManagerService$Inner$1..3.smali` | 用户切换广播 / 云控 Handler / ContentObserver |
| `com/android/nbi/MiuiNBIController.smali` | 规则引擎（生效/云控规则、Bundle 组装、云控更新） |
| `com/android/nbi/MiuiNBIRule.smali` + `$ActivityRule` + `$ViewRule` | 数据模型 |
| `com/android/nbi/MiuiParsingNBIRule.smali` | JSON 解析、云控/本地选择、写 cloudFeature 文件（660） |
| `com/android/nbi/MiuiNBIServiceStubHeadImpl.smali` | 扩展 `com.android.server.wm.MiuiNBIServiceStubHead`（仅初始化日志） |

### framework（应用进程，`miui-framework.jar` → classes.dex → 4,681 个 smali）

| 文件 | 内容 |
|---|---|
| `com/android/internal/policy/NavigationBarImmersiveController.smali` | **核心引擎（6514 行）**：视图树分析、规则分发、位图/SF 采样、颜色设置 |
| `com/android/internal/policy/DecorViewImmersiveImpl.smali` | DecorView 生命周期桥接（948 行） |
| `com/android/internal/policy/MiuiNBIManagerImpl.smali` | MiuiNBIManagerStub 实现：init / getActivityRuleInfo / allowSystemOverride / 手势设置缓存 |
| `android/app/ActivityThreadImpl.smali` | 进程初始化（NBI preInit 入口，约 1584-1595 行） |

### 未归档与已复核（2026-12-27 复核）

- **已在归档 `.analysis/nbi/framework.jar` 中确认**：`com.miui.nbi.IMiuiNBI` / `MiuiNBIManager` / `MiuiNBIManagerStub`（含 `ActivityRuleInfo`、`ViewRule`）位于 `classes6.dex`；`android.view.CompositionSamplingListener` 位于 `classes4.dex`；`android.gui.SamplingListenerArgs` 位于 `classes2.dex`。因此「`com.miui.nbi.*` 不在两个 jar 内、契约靠调用侧推断」仅适用于原始样本；归档样本中可直接核验，签名见第 9 节 9.1。
- **仍未归档 / 未复核**：`miui-framework.jar` 中的 `NavigationBarImmersiveController`、`DecorViewImmersiveImpl`、`MiuiNBIManagerImpl`、`ActivityThreadImpl` 等实现类不在归档 jar 内，相关分析沿用原始 smali 精读结论；`ColorMathUtils`、`ApplicationBottomViewCheckUtil`、`ViewAnalysisResult` 及 `ColorResult` 的类定义未归档（`miui-services.jar` 中存在 `ColorResult` 引用），仍按调用侧推断处理。

---

## 八、HyperOS 3.3（3.0.3XX）差异对照

对另一份 OS3.3 的 `miui-framework.jar` / `miui-services.jar`（jadx 反编译）与 OS4 逐类对照后确认：
**两者的 NBI 类结构与绝大多数方法签名一致，Header 可直接复用，仅少数实现在版本间不同。**

### 8.1 一致（Hook 可直接依赖）

- 服务端：`com.android.nbi.MiuiNBIController.getSystemNBIRules(String)` 仍返回
  `Bundle{ enable, versionCode, activityRules }`（键名不变；但规则注入自 3.1.0 起仅在 4.x 安装，见 8.3）。
- 控制器（`NavigationBarImmersiveController`）：
  `startFindAndUpdateNavigationBarColor(boolean)`、`handleSFColorCollected(int[])`、`enableSFSampling()`、
  `updateNavigationBarColor(boolean,int)`、`isNavBarHidden()`、`setNavigationBarForceImmersive()`、
  `registerSFSamplingListener()`、`findValueForActivity(int,String,int)`；
  字段 `mWindowingMode` / `mContext` / `mSFSamplingEnabled` / `mSFSamplingRegistered` / `mDecorView`。
  > 注意 `findValueForActivity` 实为 **三参** `(ruleType, activityClassName, defaultValue)`，早期文档按单参描述有误。
- 生命周期桥接：`DecorViewImmersiveImpl.onAttachedToWindow(DecorView, Context)`、`isVirtualDisplay(Context)`、
  字段 `mNavigationBarImmersiveController`。
- `MiuiNBIManagerImpl.init(Context)`、`isNBIEnable(Context)`、`getActivityRuleInfo(Context)`、字段 `mIsNBIEnable`。
- 颜色来源常量、Cloud/Custom 规则常量、`persist.navcolor.*` 系统属性集一致。

### 8.2 差异（已用版本分支适配）

| 项 | HyperOS 3.3（3.0.3XX） | HyperOS 4.0 |
|---|---|---|
| 手势导航判定 | `NavigationBarImmersiveController.isFullScreenGestureNav(Context)` / `isHideGestureLine(Context)`（构造与设置变化时调用，写入 `mIsFullScreenGestureNav` / `mIsHideGestureLine` 字段） | `MiuiNBIManagerImpl.isFullScreenGestureNavCached()` / `isHideGestureLineCached()`（静态缓存） |
| `onAttachedToWindow` 准入 | 先判 `Flags.navigationBarImmersivePolicy()` 与 `ComputilityLevel.getComputilityLevel() >= NORMAL`，再判 `isNBIEnable` | 移除上述两项，直接判 `isNBIEnable` |
| 控制器生命周期 | 有 `onWindowVisibilityChanged(int)` 转发 | 去掉该转发，新增 `onPause()`；创建后调用 `setActivityState(1)` |
| 默认浮动模式 | `dialogMode` / `popupMode` 解析默认值 `1`（原始对照） | 默认值 `0`（2026-12-27 归档 `miui-services.jar` 复核：`ActivityRule` 字段为无显式初始化的 `int`，`parseActivityRule` / `parseNBIRulesFromJSON` 的 `optInt` 缺省为 0） |
| `init` 副作用 | `isNBIEnable` / `getActivityRuleInfo` 内部会调 `init` | 不再内部 `init`；`init` 成功时注册手势设置 `ContentObserver` |
| 灰度/混合算法 | `ColorMathUtils` 灰度与混合实现略有出入 | 略有不同（不影响 Hook 接口） |

### 8.3 适配结论（按当前实现，2026-12-27 复核）

> 3.1.0 起规则挂载方案调整：原结论中「3.3 同样使用规则注入与残留清理、其余 Hook 直接复用无需分支」已不适用，以本节为准。实现见 `hook/.../nbi/NbiHookSupport.kt`、`hook/.../nbi/*.kt`、`app/.../rules/RuleMountStrategy.kt`、`app/.../rules/RootApplier.kt`。

- **版本门禁**：NBI 相关 Hook 统一要求沉浸支持版本（`NbiHookSupport.NBI_GATE` = `immersiveSupported`：HyperOS 3.3 / 4.0；判定统一由 `SystemVersion` 按主版本 + 版本号第三段百位计算，兼容 `OS3.3` 与 `OS3.0.3XX` 写法）；不满足时按 `HookSkippedException` 主动跳过（不安装、不记录失败）。
- **规则挂载**：
  - **HyperOS 4.x**：`NbiRuleInjectHook` 与 `NbiLegacyCleanupHook`（门禁 `NbiHookSupport.OS4_GATE`，仅 4.x）在 system_server 侧生效。规则注入以官方 `getSystemNBIRules` 返回的 Bundle 为基底，按活动覆盖合并模块载荷（模块优先），并强制 `enable=true`、清空 `versionCode`；残留清理先于注入执行，把 `.bak` 还原回规则文件并删除备份与标记文件。
  - **HyperOS 3.3（以及 2.2 / 3.0）**：不安装上述两个 Hook。由 App 侧 `RootApplier` 以 Root 读取当前官方规则文件为基底（云控文件优先，回退 `/system_ext/etc/nbi/` 内置文件），合并后写回 `/data/system/cloudFeature_navigation_bar_immersive_rules_list.json`（2.2 为 `.xml`）。首次写入前保留 `.bak` 并写 `/data/system/HyperNavBarRules` 标记，随后执行 `cmd miui_navigation_bar_immersive update` 触发重载。写回时同样对模块涉及应用强制 `enable=true` 并移除 `disableVersionCode`，以等价实现「规则注入 / 忽略版本阈值」。因此 3.3 上应用规则需要 Root；4.x 规则由运行期注入挂载，无需 Root。
- **强制生效系列（`NBI_GATE`，3.3 / 4.0 通用）**：
  - `ForceGestureNavHook` 分版本：3.3 分支 Hook 控制器实例方法 `isFullScreenGestureNav(Context)` / `isHideGestureLine(Context)`；4.0 分支 Hook `MiuiNBIManagerImpl.isFullScreenGestureNavCached()` / `isHideGestureLineCached()`。
  - `ForceNbiEnableHook` 分版本：两版本共用 `onAttachedToWindow` 补初始化逻辑；3.3 分支额外绕过 `Flags.navigationBarImmersivePolicy()` 与 `ComputilityLevel.getComputilityLevel() >= NORMAL` 准入判断（4.0 官方已移除这两项判断，无对应分支）。
  - `ForceNbiInitHook`（`init` 后强制 `mIsNBIEnable=true`，对应「忽略版本阈值」中 `disableVersionCode` / `allowSystemOverride` 导致的禁用）、`ForceBypassE2eHook`、`ForceBypassVirtualDisplayHook`、`ForceShowNavHook`、`ForceFullscreenHook`：两版本共用同一实现，无需版本分支。
- **手势提示线（SystemUI `GestureHandleHook`）**：不属于 NBI 规则 Hook，仅 HyperOS 4.0 安装（`isOs4` 门禁），3.3 及以下主动跳过；详见 `docs/features.md`。

---

## 九、修订记录与证据边界

### 9.1 已复核的接口契约（2026-12-27）

基于 HyperNavBar 工作区归档的 `.analysis/nbi/framework.jar`、`.analysis/nbi/miui-services.jar` 的 jadx 1.5.1 单类反编译：

- **`com.miui.nbi.IMiuiNBI`**（AIDL，`DESCRIPTOR = "com.miui.nbi.IMiuiNBI"`）：事务 1 `getSystemNBIRules(String)`、事务 2 `registerColorSamplingListener(IBinder, int, int[], SamplingListenerArgs)`、事务 3 `unregisterColorSamplingListener(IBinder)`。
- **`com.miui.nbi.MiuiNBIManager`**：`IS_NBI_ENABLE = SystemProperties.getBoolean("persist.miui.nbi_enable", true)`；静态 `getSystemNBIRules(pkgName)` 经 `ServiceManager.getService("miui_navigation_bar_immersive")` 取得 `IMiuiNBI` 后转发（服务为空时返回 `null`）。
- **`com.miui.nbi.MiuiNBIManagerStub`**（接口）：`init(Context)`、`isNBIEnable(Context)`、`getDisableVersionCode()`（接口默认返回 `-1`）、`getActivityRuleInfo(Context)`、`registerColorSamplingListener(...)`、`unregisterColorSamplingListener(IBinder)`；`sInstance` 在 `IS_NBI_ENABLE = false` 时退回默认空实现。
  - `ActivityRuleInfo` 共 **7 张 Map**：`ruleTypeMap`、`colorMap`、`viewRulesMap`（值 `List<ViewRule>`）、`dialogTypeMap`、`popupTypeMap`、`sfTypeMap`、`appNavColorDisabledMap`；`ViewRule` 字段 `viewName` / `iD`。
- **`android.view.CompositionSamplingListener`**（MIUI 扩展，`framework.jar` `classes4.dex`）：常量 `LISTENER_PRIORITY_DEFAULT = 100`、`LISTENER_PRIORITY_GAME_AI = 200`、`LISTENER_PRIORITY_NAVBAR = 300`；`registerPixelColorListener(IBinder, int displayId, int[] samplingPixels, SamplingListenerArgs)` 校验 `displayId == 0`、`samplingPixels != null`、`args.tag` 非空后调用 native `nativeRegisterPixelColorListenerIBinder`；`unregisterPixelColorListener(IBinder)` 对应 native 注销；像素颜色回调为 `onPixelColorCollected(int[])`。
- **`android.gui.SamplingListenerArgs`**（`Parcelable`，`framework.jar` `classes2.dex`）：字段 `tag`、`prio`（默认 `0`）、`miCompatScale`（默认 `0.0f`）、`activityName`；与服务端 `SamplingListenerArgs{ tag="NavBar", prio=300, miCompatScale, activityName }` 的使用一致。
- **服务端复核**：`MiuiNBIManagerService$Inner.getSystemNBIRules` 对空包名或空 Bundle 返回 `null`；`MiuiNBIManagerService` 提供的是静态字段 `isEnableNBIAllApp`（默认 `false`）；`MiuiParsingNBIRule.loadEffectiveNBIRuleConfig` 在 `hasCloud && cloudVersion >= localVersion` 时选云控，否则本地，两者皆无时 `mAppliedConfigVersion = -1`。

### 9.2 未复核项与证据边界

- **样本版本信息缺失**：原文与归档资产均未记录 OS 4 / OS 3.3 样本的具体版本号、构建号、机型与提取时间；`.analysis/` 为 HyperNavBar 工作区的本地分析目录（被 `.gitignore` 忽略、未纳入版本库）。结论仅对归档样本与原始 smali 分析负责，不等同于对所有 4.0 / 3.3 构建号的保证。
- **`miui-framework.jar` 侧实现类未归档**：`NavigationBarImmersiveController`、`DecorViewImmersiveImpl`、`MiuiNBIManagerImpl`、`ActivityThreadImpl` 不在 `.analysis/nbi/*.jar` 中，第 3 节与第 8 节中关于这些类的签名、字段与行为结论沿用原始 baksmali 精读，本次未重新复核；其中 `viewRules` 经 `ActivityRuleInfo.viewRulesMap` 传入控制器已确认，但控制器内的具体消费路径仍属未复核项。
- **反编译工具差异**：`MiuiParsingNBIRule.parseNBIRulesFromJSON` 在 jadx 1.5.1 下的控制流还原存在缺陷（见 `.analysis/nbi/jadx-parsing-bad`）；本报告对其仅采信可直接对应的常量与 `optInt` 默认值，不采信其分支结构。`MiuiNBIController.parseActivityRule` 反编译完整、可完整复核。
- **默认值版本差异的来源**：3.3 解析默认值 `1` 来自原始对照分析（3.3 样本未归档）；4.0 解析默认值 `0` 已由归档 `miui-services.jar` 复核。后续若复核 3.3，应补录样本构建号并保留 jar 校验哈希。
- **行号说明**：正文引用的 smali 行号对应原始反汇编文件，归档中不含这些 smali 文件，无法直接复现行号；复核时应按「类 + 方法 + 常量值」检索。
- **外部规则仓库（HyperNavBarRules）**：已核对 `document.md`、规则数据与脚本——`disableVersionCode`（`≤`）、`enable` / `enable31`（OR）、`dialogMode` / `popupMode`（默认 1，生成时显式写出）口径与 HyperNavBar 适配文档一致，`rules/immerse_rules.json` 未使用 `disableVersionCode` / `enable31` / `viewRules` 等高级字段；其 `nbi-reverse-engineering.md` 副本已同步为本次修订版本，并同步修正了 `hookExcluded` 等过期说明。

### 9.3 修订记录

| 日期 | 修订内容 |
|---|---|
| 2026-08-18 | 初版：OS 4 `miui-services.jar` / `miui-framework.jar` 反汇编精读。 |
| 2026-09-27 | 新增第 8 节：HyperOS 3.3（3.0.3XX）与 4.0 差异对照。 |
| 2026-12-27 | 重写 8.3 适配结论以匹配 3.1.0+ 当前实现（3.3 改为 Root 文件挂载、OS4 专属门禁、各强制 Hook 分支说明）；修正 `dialogMode` / `popupMode` 默认值矛盾（区分 3.3=1 / 4.0=0 并说明模块显式写出）；将 `ActivityRuleInfo` 更正为 7 张 Map 并更新 `viewRules` 状态；将 `com.miui.nbi.*`、`CompositionSamplingListener`、`SamplingListenerArgs` 契约从「推断」更新为「已复核」，并列出未归档项；修正 `isEnableNBIAllApp` 为静态字段、补充 `persist.miui.nbi_enable`；新增第 9 节证据边界与修订记录。 |

---

*报告生成：基于 baksmali 2.5.2 反汇编结果逐类精读；2026-12-27 修订基于 jadx 1.5.1 单类反编译复核归档 jar；所有行号对应原始 smali 文件（未归档）。*
