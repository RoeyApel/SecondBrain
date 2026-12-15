---
name: wear-compose-m3
description: Guidance for Wear OS Compose Material3 (Wear Compose Material 3 / Wear
  Compose Material3) Android watch and wearable apps. Covers creating, updating, and
  migrating projects (Material 2.5 and Horologist migration) using androidx.wear.compose.material3,
  androidx.wear.compose.foundation, and androidx.wear.compose.navigation3, including
  AppScaffold, ScreenScaffold, TransformingLazyColumn, one-handed gestures, ambient
  mode, and previews. Don't use for mobile, tablet, or TV Compose apps.
license: Complete terms in LICENSE.txt
metadata:
  author: Google LLC
  last-updated: '2026-11-19'
  keywords:
  - Wear OS
  - Compose
  - Material3
  - Horologist
  - TransformingLazyColumn
  - ScalingLazyColumn
  - AppScaffold
  - ScreenScaffold
  - EdgeButton
  - SwipeDismissableSceneStrategy
  - Material 2.5
  - ambient mode
  - one-handed gestures
  - oneHandedGesture
---

## Prerequisites and compatibility

1. **Current Wear OS Compose version in-use:** To find the installed library version, read `gradle/libs.versions.toml` or `build.gradle.kts` directly. Don't run `./gradlew dependencies` or other shell commands to resolve versions.
2. **Wear OS Compose Material3 version:** If an internal tool is available to establish the **latest stable version** `{VERSION}` of `androidx.wear.compose:compose-material3`, use that tool.
   - Otherwise, fetch the [official Maven metadata XML](https://dl.google.com/dl/android/maven2/androidx/wear/compose/compose-material3/maven-metadata.xml) to identify `{VERSION}` (highest number, ignoring `-alpha`, `-beta`, or `-rc`).
3. **Strict compliance:** If a version is listed as stable, you MUST use it, unless overridden by the user. Do not downgrade based on initial "Unresolved reference" errors in the editor or outdated web search results.
4. **Kotlin \& Compose compiler:** Use Kotlin **2.0.0+** with the `org.jetbrains.kotlin.plugin.compose` Gradle plugin.
5. **Min SDK:** Ensure `minSdk` is at least **25**.
6. **Compile SDK \& AGP:** Ensure `compileSdk` and AGP meet the library's AAR metadata floors (`compileSdk >= 35` and `AGP >= 8.6.0` for `1.6.x`; `compileSdk >= 37` and `AGP >= 9.1.0` for `1.7.x`). Whenever you upgrade `androidx.wear.compose` to `1.7.x` in `libs.versions.toml` or `build.gradle.kts`, you **MUST** also update `compileSdk = 37` (or higher) in `app/build.gradle.kts`.

## Gotchas

1. **Mandatory sync and validation:** After updating versions in `libs.versions.toml` or `build.gradle.kts`, perform a Gradle sync (or `./gradlew assembleDebug`) before refactoring, and run `./gradlew assembleDebug` after refactoring to verify the build. Do **NOT** rely on `./gradlew compileDebugKotlin` alone, because it skips `:app:checkDebugAarMetadata` and hides `compileSdk` mismatches.
2. **Prohibition of guessing (error protocol):** If you encounter an 'Unresolved Reference' or API mismatch after a successful sync, do not attempt to 'fix' it by downgrading the library version.

## Capabilities and tools

### Capability 1: Migration, updates, and adding features

Use this guidance when migrating from an older version of Wear OS Compose or
Horologist, updating an existing Wear Compose Material3 project, or adding
features.

1. Unless otherwise indicated by the developer, use the latest stable version of Wear Compose Material3 from `{VERSION}` (superseding any literal version strings in the migration guide).
2. When migrating from Material 2.5 or Horologist, read the [migration guide](migrate-to-material3.md) and use its official component mappings.
3. Before refactoring any component (for example, `Chip` -\> `Button`), check the parameter names, slot types, and "Expressive" design tokens.
4. Do not use the Horologist Composables, Compose Layout, or Compose Material libraries; replace Horologist components with Wear Compose M3 equivalents (`AppScaffold` -\> M3 `AppScaffold`, `ScreenScaffold` -\> M3 `ScreenScaffold`, `ScalingLazyColumn` -\> `TransformingLazyColumn`, `ResponsiveListHeader` -\> `ListHeader`, `PagerScreen` -\> `HorizontalPagerScaffold`, `Chip` -\> `Button`, `Confirmation` -\> `ConfirmationDialog`).
5. **Always** check against the component guidance in Capability 3.
6. Expect screenshot tests to fail when migrating or updating components: expected defaults for padding and positioning will have changed. Do not seek to artificially match the previous screenshot, but give preference to the Material3 defaults.

### Capability 2: Component samples

Use this table of reference to find canonical samples for Wear Compose
components.
When working with a Wear Compose component, you must use the samples linked
from the table to ensure you know how to correctly use it.

**Important:** Symbols marked with `[alpha]`, `[beta]`, or `[rc]` are only
available in that pre-release track and are **not** in stable `{VERSION}`. Do
not use them unless the project explicitly targets that pre-release version.

#### Material 3 components in `androidx.wear.compose.material3.*`

| Component / Symbol | Reference Samples |
|---|---|
| `AlertDialog`, `AlertDialogDefaults` | [AlertDialogSample](AlertDialogSample.kt.md) |
| `AnimatedPage`, `HorizontalPagerScaffold`, `VerticalPagerScaffold` | [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [PageIndicatorSample](PageIndicatorSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md) |
| `AnimatedText`, `rememberAnimatedTextFontRegistry` | [AnimatedTextSample](AnimatedTextSample.kt.md) |
| `AppCard` | [CardSample](CardSample.kt.md) |
| `AppScaffold` | [ListHeaderSample](ListHeaderSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ArcProgressIndicator`, `ArcProgressIndicatorDefaults`, `CircularProgressIndicator`, `CircularProgressIndicatorDefaults`, `ProgressIndicatorDefaults`, `SegmentedCircularProgressIndicator`, `drawCircularProgressIndicator` | [ProgressIndicatorSample](ProgressIndicatorSample.kt.md) |
| `Button` | [AlertDialogSample](AlertDialogSample.kt.md), [AnimatedTextSample](AnimatedTextSample.kt.md), [ButtonGroupSample](ButtonGroupSample.kt.md), [ButtonSample](ButtonSample.kt.md), [DatePickerSample](DatePickerSample.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [FadingExpandingLabelSample](FadingExpandingLabelSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [PageIndicatorSample](PageIndicatorSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md), [PickerSample](PickerSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [StepperSample](StepperSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TimePickerSample](TimePickerSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ButtonDefaults` | [ButtonSample](ButtonSample.kt.md), [CurvedTextSamples](CurvedTextSamples.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [EdgeButtonSample](EdgeButtonSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [PlaceholderSample](PlaceholderSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [TextButtonSample](TextButtonSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ButtonGroup` | [ButtonGroupSample](ButtonGroupSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md) |
| `Card` | [CardSample](CardSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `CardDefaults` | [CardSample](CardSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `CheckboxButton` | [CheckboxButtonSample](CheckboxButtonSample.kt.md), [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md) |
| `ChildButton`, `OutlinedButton` | [ButtonSample](ButtonSample.kt.md) |
| `ColorScheme`, `dynamicColorScheme` | [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md) |
| `CompactButton`, `CompactButtonDefaults` | [ButtonSample](ButtonSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ConfirmationDialog`, `ConfirmationDialogDefaults`, `FailureConfirmationDialog`, `SuccessConfirmationDialog`, `confirmationDialogCurvedText` | [ConfirmationDialogSample](ConfirmationDialogSample.kt.md) |
| `CurvedTextDefaults` | [CurvedTextSamples](CurvedTextSamples.kt.md) |
| `DatePicker`, `DatePickerType` | [DatePickerSample](DatePickerSample.kt.md) |
| `EdgeButton` | [EdgeButtonSample](EdgeButtonSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `EdgeButtonSize` | [EdgeButtonSample](EdgeButtonSample.kt.md) |
| `FadingExpandingLabel` | [FadingExpandingLabelSample](FadingExpandingLabelSample.kt.md) |
| `FilledIconButton`, `FilledTonalIconButton`, `IconButtonColors`, `IconButtonShapes`, `OutlinedIconButton` | [IconButtonSample](IconButtonSample.kt.md) |
| `FilledTonalButton` | [AlertDialogSample](AlertDialogSample.kt.md), [ButtonSample](ButtonSample.kt.md), [ConfirmationDialogSample](ConfirmationDialogSample.kt.md), [OpenOnPhoneDialogSample](OpenOnPhoneDialogSample.kt.md), [PlaceholderSample](PlaceholderSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md) |
| `HorizontalPageIndicator`, `VerticalPageIndicator` | [PageIndicatorSample](PageIndicatorSample.kt.md) |
| `Icon` | [AlertDialogSample](AlertDialogSample.kt.md), [ButtonSample](ButtonSample.kt.md), [CardSample](CardSample.kt.md), [CheckboxButtonSample](CheckboxButtonSample.kt.md), [ConfirmationDialogSample](ConfirmationDialogSample.kt.md), [CurvedTextSamples](CurvedTextSamples.kt.md), [DatePickerSample](DatePickerSample.kt.md), [EdgeButtonSample](EdgeButtonSample.kt.md), [IconButtonSample](IconButtonSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [PlaceholderSample](PlaceholderSample.kt.md), [ProgressIndicatorSample](ProgressIndicatorSample.kt.md), [RadioButtonSample](RadioButtonSample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [SwitchButtonSample](SwitchButtonSample.kt.md), [TimePickerSample](TimePickerSample.kt.md) |
| `IconButton` | [IconButtonSample](IconButtonSample.kt.md), [LevelIndicatorSample](LevelIndicatorSample.kt.md), [ProgressIndicatorSample](ProgressIndicatorSample.kt.md) |
| `IconButtonDefaults` | [IconButtonSample](IconButtonSample.kt.md), [ProgressIndicatorSample](ProgressIndicatorSample.kt.md) |
| `IconToggleButton`, `IconToggleButtonDefaults` | [IconToggleButtonSample](IconToggleButtonSample.kt.md) |
| `LevelIndicator` | [LevelIndicatorSample](LevelIndicatorSample.kt.md) |
| `LinearProgressIndicator` | [LinearProgressIndicatorSample](LinearProgressIndicatorSample.kt.md) |
| `ListHeader` | [ListHeaderSample](ListHeaderSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ListHeaderDefaults` | [ListHeaderSample](ListHeaderSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ListSubHeader` | [ListHeaderSample](ListHeaderSample.kt.md) |
| `LocalOneHandedGestureEnabled`, `OneHandedGestureDefaults`, `OneHandedGestureHorizontalPageIndicator`, `OneHandedGesturePageIndicatorState`, `OneHandedGesturePriority`, `OneHandedGestureScrollIndicator`, `OneHandedGestureScrollIndicatorState`, `OneHandedGestureVerticalPageIndicator` | [OneHandedGestureSamples](OneHandedGestureSamples.kt.md) |
| `MaterialTheme` | [AlertDialogSample](AlertDialogSample.kt.md), [ButtonSample](ButtonSample.kt.md), [CardSample](CardSample.kt.md), [CurvedTextSamples](CurvedTextSamples.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [LinearProgressIndicatorSample](LinearProgressIndicatorSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md), [ProgressIndicatorSample](ProgressIndicatorSample.kt.md), [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md), [TimeTextSample](TimeTextSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md) |
| `OneHandedGestureAction`, `OneHandedGestureClickIndicator`, `OneHandedGestureClickIndicatorState`, `oneHandedGesture`, `rememberOneHandedGestureConfiguration` | [ButtonSample](ButtonSample.kt.md), [CardSample](CardSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md) |
| `OpenOnPhoneDialog`, `OpenOnPhoneDialogDefaults`, `openOnPhoneDialogCurvedText` | [OpenOnPhoneDialogSample](OpenOnPhoneDialogSample.kt.md) |
| `OutlinedCard` | [CardSample](CardSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `PagerScaffoldDefaults` | [PageIndicatorSample](PageIndicatorSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md) |
| `Picker` | [PickerSample](PickerSample.kt.md) |
| `PickerGroup` | [PickerGroupSample](PickerGroupSample.kt.md) |
| `RadioButton`, `SplitRadioButton` | [RadioButtonSample](RadioButtonSample.kt.md) |
| `ResponsiveTransformationSpec`, `TransformationVariableSpec` | [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md) |
| `RevealValue`, `SwipeToReveal`, `SwipeToRevealDefaults`, `rememberRevealState` | [SwipeToRevealSample](SwipeToRevealSample.kt.md) |
| `ScreenScaffold` | [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `ScreenScaffoldDefaults`, `ScrollIndicator` | [ScrollIndicatorSample](ScrollIndicatorSample.kt.md) |
| `ScreenStage`, `scrollAway` | [ScrollAwaySample](ScrollAwaySample.kt.md) |
| `Slider`, `SliderDefaults` | [SliderSample](SliderSample.kt.md) |
| `SplitCheckboxButton` | [CheckboxButtonSample](CheckboxButtonSample.kt.md) |
| `SplitSwitchButton` | [SwitchButtonSample](SwitchButtonSample.kt.md) |
| `Stepper`, `StepperLevelIndicator`, `rangeSemantics` | [StepperSample](StepperSample.kt.md) |
| `StepperDefaults` | [LevelIndicatorSample](LevelIndicatorSample.kt.md), [StepperSample](StepperSample.kt.md) |
| `SurfaceTransformation` | [AlertDialogSample](AlertDialogSample.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `SwipeToDismissBox` | [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md) |
| `SwitchButton` | [AlertDialogSample](AlertDialogSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [SwitchButtonSample](SwitchButtonSample.kt.md) |
| `Text` | [AlertDialogSample](AlertDialogSample.kt.md), [AnimatedTextSample](AnimatedTextSample.kt.md), [ButtonGroupSample](ButtonGroupSample.kt.md), [ButtonSample](ButtonSample.kt.md), [CardSample](CardSample.kt.md), [CheckboxButtonSample](CheckboxButtonSample.kt.md), [ConfirmationDialogSample](ConfirmationDialogSample.kt.md), [DatePickerSample](DatePickerSample.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [EdgeButtonSample](EdgeButtonSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [OpenOnPhoneDialogSample](OpenOnPhoneDialogSample.kt.md), [PageIndicatorSample](PageIndicatorSample.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md), [PickerGroupSample](PickerGroupSample.kt.md), [PickerSample](PickerSample.kt.md), [PlaceholderSample](PlaceholderSample.kt.md), [RadioButtonSample](RadioButtonSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [StepperSample](StepperSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [SwitchButtonSample](SwitchButtonSample.kt.md), [TextButtonSample](TextButtonSample.kt.md), [TextToggleButtonSample](TextToggleButtonSample.kt.md), [TimePickerSample](TimePickerSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `TextButton` | [TextButtonSample](TextButtonSample.kt.md) |
| `TextButtonDefaults` | [TextButtonSample](TextButtonSample.kt.md), [TextToggleButtonSample](TextToggleButtonSample.kt.md) |
| `TextToggleButton`, `TextToggleButtonDefaults`, `touchTargetAwareSize` | [TextToggleButtonSample](TextToggleButtonSample.kt.md) |
| `TimePicker`, `TimePickerType` | [TimePickerSample](TimePickerSample.kt.md) |
| `TimeText` | [ScrollAwaySample](ScrollAwaySample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [TimeTextSample](TimeTextSample.kt.md) |
| `TimeTextDefaults`, `timeTextCurvedText` | [TimeTextSample](TimeTextSample.kt.md) |
| `TitleCard` | [CardSample](CardSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md) |
| `TransformationSpec` | [TransformationSpecSample](TransformationSpecSample.kt.md) |
| `curvedText` | [CurvedTextSamples](CurvedTextSamples.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [TimeTextSample](TimeTextSample.kt.md) |
| `firstVisibleItemLayoutItemInfo`, `layoutItemInfoOf`, `rememberTransformingLazyColumnFirstLayoutItemProvider` | [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `placeholder`, `placeholderShimmer`, `rememberPlaceholderState` | [PlaceholderSample](PlaceholderSample.kt.md) |
| `rememberPickerState` | [PickerGroupSample](PickerGroupSample.kt.md), [PickerSample](PickerSample.kt.md) |
| `rememberTransformationSpec`, `transformedHeight` | [AlertDialogSample](AlertDialogSample.kt.md), [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `timeTextSeparator` | [ScrollAwaySample](ScrollAwaySample.kt.md), [TimeTextSample](TimeTextSample.kt.md) |

#### Foundation components in `androidx.wear.compose.foundation.*`

| Component / Symbol | Reference Samples |
|---|---|
| `AmbientMode`, `LocalAmbientModeManager`, `rememberAmbientModeManager` | [AmbientModeSample](AmbientModeSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md) |
| `AmbientTickEffect` | [AmbientModeSample](AmbientModeSample.kt.md) |
| `BasicSwipeToDismissBox` | [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/SwipeToDismissBoxSample.kt.md) |
| `CurvedAlignment`, `CurvedTextStyle`, `angularGradientBackground`, `angularSize`, `basicCurvedText`, `clearAndSetSemantics`, `curvedColumn`, `padding`, `radialGradientBackground`, `radialSize`, `semantics`, `size` | [CurvedWorldSample](CurvedWorldSample.kt.md) |
| `CurvedDirection`, `CurvedLayout`, `angularSizeDp`, `background`, `curvedBox`, `curvedComposable`, `curvedRow` | [CurvedTextSamples](CurvedTextSamples.kt.md), [CurvedWorldSample](CurvedWorldSample.kt.md) |
| `CurvedModifier` | [CurvedTextSamples](CurvedTextSamples.kt.md), [CurvedWorldSample](CurvedWorldSample.kt.md), [TimeTextSample](TimeTextSample.kt.md) |
| `HorizontalPager`, `VerticalPager`, `rememberPagerState` | [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [PageIndicatorSample](PageIndicatorSample.kt.md), [PagerSamples](PagerSamples.kt.md), [PagerScaffoldSample](PagerScaffoldSample.kt.md) |
| `PagerDefaults` | [PagerScaffoldSample](PagerScaffoldSample.kt.md) |
| `RotaryScrollableDefaults` | [PagerScaffoldSample](PagerScaffoldSample.kt.md), [RotarySamples](RotarySamples.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md) |
| `RotarySnapLayoutInfoProvider`, `rotaryScrollable` | [RotarySamples](RotarySamples.kt.md) |
| `ScrollInfoProvider` | [ScrollAwaySample](ScrollAwaySample.kt.md) |
| `SwipeToDismissValue`, `edgeSwipeToDismiss`, `rememberSwipeToDismissBoxState` | [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/SwipeToDismissBoxSample.kt.md), [SwipeToDismissBoxSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/SwipeToDismissBoxSample.kt.md) |
| `TransformingLazyColumn` | [DynamicColorSchemeSample](DynamicColorSchemeSample.kt.md), [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformationSpecSample](TransformationSpecSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `TransformingLazyColumnDefaults` | [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md) |
| `TransformingLazyColumnFirstLayoutItemProvider` | [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `TransformingLazyColumnItemScrollProgress` | [TransformationSpecSample](TransformationSpecSample.kt.md) |
| `expandableButton`, `expandableItem`, `expandableItems`, `rememberExpandableState` | [ExpandableSample](ExpandableSample.kt.md) |
| `hierarchicalFocusGroup` | [HierarchicalFocusSample](HierarchicalFocusSample.kt.md) |
| `items` | [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md) |
| `itemsIndexed` | [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `rememberTransformingLazyColumnState` | [ListHeaderSample](ListHeaderSample.kt.md), [OneHandedGestureSamples](OneHandedGestureSamples.kt.md), [ScaffoldSample](ScaffoldSample.kt.md), [ScrollAwaySample](ScrollAwaySample.kt.md), [ScrollIndicatorSample](ScrollIndicatorSample.kt.md), [SurfaceTransformationSample](SurfaceTransformationSample.kt.md), [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md), [SwipeToRevealSample](SwipeToRevealSample.kt.md), [TransformingLazyColumnNotificationsSample](TransformingLazyColumnNotificationsSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/foundation/TransformingLazyColumnSample.kt.md), [TransformingLazyColumnSample](Skills/Skills%20under%20review%20(ignore%20now)/Google%20Skills/wear-compose-m3/references/material3/TransformingLazyColumnSample.kt.md) |
| `requestFocusOnHierarchyActive` | [HierarchicalFocusSample](HierarchicalFocusSample.kt.md), [RotarySamples](RotarySamples.kt.md) |
| `weight` | [CurvedWorldSample](CurvedWorldSample.kt.md), [TimeTextSample](TimeTextSample.kt.md) |

#### Navigation 3 components in `androidx.wear.compose.navigation3.*`

| Component / Symbol | Reference Samples |
|---|---|
| `rememberSwipeDismissableSceneStrategy` | [SwipeDismissableSceneStrategySample](SwipeDismissableSceneStrategySample.kt.md) |

### Capability 3: Component guidance

**Mandatory**: Use this capability as a checklist against any component use. It
provides more holistic guidance on how to use each component in practice, beyond
the component syntax.

1. `AppScaffold` and `ScreenScaffold`
   - \[ \] Use `AppScaffold` as the outer container, with `ScreenScaffold` children.
   - \[ \] Use only **ONE** `AppScaffold` and any number of `ScreenScaffold`.
2. `ScalingLazyColumn` - Use `TransformingLazyColumn` instead.
3. `TransformingLazyColumn` - You will need the following imports:


   ```kotlin
   import androidx.wear.compose.foundation.lazy.TransformingLazyColumn
   import androidx.wear.compose.foundation.lazy.TransformingLazyColumnDefaults
   import androidx.wear.compose.foundation.lazy.rememberTransformingLazyColumnState
   // ...
   import androidx.wear.compose.material3.lazy.rememberTransformationSpec
   import androidx.wear.compose.material3.lazy.transformedHeight
   ```

   <br />

   **Canonical example**:


   ```kotlin
   val columnState = rememberTransformingLazyColumnState()
   val transformationSpec = rememberTransformationSpec()
   ScreenScaffold(
       scrollState = columnState
   ) { contentPadding ->
       TransformingLazyColumn(
           state = columnState,
           contentPadding = contentPadding
       ) {
           item {
               ListHeader(
                   modifier = Modifier
                       .fillMaxWidth()
                       .transformedHeight(this, transformationSpec)
                       .minimumVerticalContentPadding(ListHeaderDefaults.minimumTopListContentPadding),
                   transformation = SurfaceTransformation(transformationSpec)
               ) {
                   Text(text = "Header")
               }
           }
           // ... other items
           item {
               Button(
                   modifier = Modifier
                       .fillMaxWidth()
                       .transformedHeight(this, transformationSpec)
                       .minimumVerticalContentPadding(ButtonDefaults.minimumVerticalListContentPadding),
                   transformation = SurfaceTransformation(transformationSpec),
                   onClick = { /* ... */ },
                   icon = {
                       Icon(
                           imageVector = Icons.Default.Build,
                           contentDescription = "build",
                       )
                   },
               ) {
                   Text(
                       text = "Build",
                       maxLines = 1,
                       overflow = TextOverflow.Ellipsis,
                   )
               }
           }
       }
   }
   ```

   <br />

   - \[ \] Use `TransformingLazyColumn` instead of `ScalingLazyColumn`.
   - \[ \] You must pass the `contentPadding` parameter from `ScreenScaffold` to the `TransformingLazyColumn`.
   - \[ \] Use the `minimumVerticalContentPadding` modifier to achieve required padding top and bottom.
     - This expects a value from defaults, such as `ButtonDefaults`, `CardDefaults`, `ListHeaderDefaults`.
     - Note: This is a scoped modifier available within `TransformingLazyColumnItemScope`.
   - \[ \] Ensure items morph and scale (apply to components **within** `TransformingLazyColumn`, not the list itself):
     - \[ \] Use `Modifier.transformedHeight(this, transformationSpec)`.
     - \[ \] Use `transformation = SurfaceTransformation(transformationSpec)`.
   - \[ \] If configuring a list for snapping, use `flingBehavior` and `rotaryScrollableBehavior` **together**:


   ```kotlin
   val columnState = rememberTransformingLazyColumnState()
   ScreenScaffold(scrollState = columnState) { contentPadding ->
       TransformingLazyColumn(
           state = columnState,
           flingBehavior = TransformingLazyColumnDefaults.snapFlingBehavior(columnState),
           rotaryScrollableBehavior = RotaryScrollableDefaults.snapBehavior(columnState)
       ) {
           // ...
           // ...
       }
   }
   ```

   <br />

4. `ScreenScaffold`

   - \[ \] Guard the `scrollIndicator` with `!LocalScrollCaptureInProgress.current` (`androidx.compose.ui.platform`).
5. `EdgeButton`

   - \[ \] Do **NOT** use as the final item within a `TransformingLazyColumn`. Instead, use the slot in `ScreenScaffold`.
   - \[ \] When used in a `TransformingLazyColumn`, add the required overscroll behavior:


   ```kotlin
   val columnState = rememberTransformingLazyColumnState()
   ScreenScaffold(
       scrollState = columnState,
       edgeButton = {
           EdgeButton(
               onClick = { /* TODO */ },
               modifier = Modifier.scrollable(
                   columnState,
                   orientation = Orientation.Vertical,
                   reverseDirection = true,
                   // Apply overscroll to the EdgeButton for proper scrolling behavior.
                   overscrollEffect = rememberOverscrollEffect(),
               )
           ) {
               Text("More")
           }
       }
   ) { contentPadding ->
       TransformingLazyColumn(
           contentPadding = contentPadding,
           state = columnState,
       ) {
           // ...
           // ...
       }
   }
   ```

   <br />

6. `Column`

   - \[ \] USE as a direct child of `ScreenScaffold` *if* the screen will **never** scroll, even with the largest system font.
   - \[ \] Use `TransformingLazyColumn` instead for all other cases.
7. Styles

   - \[ \] Do **NOT** hard-code text sizes, use `typography` from `MaterialTheme`.
   - \[ \] Do **NOT** hard-code colors, use `colorScheme` from `MaterialTheme`.
8. Use component defaults:

   - \[ \] Components such as `Button` have a corresponding `ButtonDefaults` object.
   - \[ \] Check for and use the `*Defaults` object for any component when working with padding and styling values, in preference to hard-coded values.
9. Use Wear-specific preview annotations
   (`androidx.wear.compose.ui.tooling.preview`):

   - \[ \] `@WearPreviewDevices`
   - \[ \] `@WearPreviewFontScales`
   - \[ \] Ensure the `androidx.wear.compose:compose-ui-tooling` dependency is included.
10. Ambient mode

    - \[ \] Use `LocalAmbientModeManager` (provided by `CompositionLocalProvider` and `rememberAmbientModeManager()`) instead of `AmbientLifecycleObserver`.
11. Navigation

    - \[ \] When adding navigation fresh, use Navigation3 (`androidx.wear.compose:compose-navigation3`).
    - \[ \] Use `rememberSwipeDismissableSceneStrategy()` / `SwipeDismissableSceneStrategy` (`androidx.wear.compose.navigation3`).
12. Comments

    - \[ \] Where any Kotlin file has been modified, ensure that the existing comments are up to date and accurately reflect any changes to the implementation.
13. `HorizontalPager` or `VerticalPager`

    - \[ \] Use the Composable hierarchy in this order: `AppScaffold`, `HorizontalPagerScaffold`, `HorizontalPager`, `AnimatedPage`, `ScreenScaffold`. Or similarly for `VerticalPager`.
14. One-handed gestures (`androidx.wear.compose.material3.onehandedgesture`)

    - \[ \] Key APIs (requires Wear Compose Material3 `1.7.0+` and `compileSdk = 37`):
      - `rememberOneHandedGestureConfiguration(action =
        OneHandedGestureAction.Primary, gestureId = "...")`
      - `remember { OneHandedGestureClickIndicatorState() }`
      - `Modifier.oneHandedGesture(gestureConfiguration = gestureConfig,
        onGestureLabel = "...", interactionSource = interactionSource,
        onGestureAvailable = { ... }, onGesture = { ... })`
      - `OneHandedGestureClickIndicator(gestureConfiguration =
        gestureConfig, state = indicatorState) { ... }`
    - \[ \] Place `OneHandedGestureClickIndicator` **inside** the button or card `content` slot (wrapping the inner `Icon`, `Text`, or `ButtonDefaults.Content`), **NEVER** around the outer `Button`, `IconButton`, or `Card` (wrapping the outer component hides its background and border during the hint animation).
    - \[ \] Pass the same `MutableInteractionSource` instance to both the clickable component and `Modifier.oneHandedGesture`.
    - \[ \] In `1.7.x`, guard `showIndicator()` in `onGestureAvailable` with a remembered boolean flag (resetting on `Lifecycle.Event.ON_STOP` using `LifecycleEventEffect`) or remember the `Modifier.oneHandedGesture` instance so recompositions (such as toggling `"play"`/`"pause"` labels) do not replay the hint animation.
    - \[ \] You must pass an explicit, stable `gestureId` string to `rememberOneHandedGestureConfiguration` when a gesture-enabled component is inside conditional `if`/`else` branches, and you must provide `CompositionLocalProvider(LocalOneHandedGestureEnabled provides
      enabled)` when the control has an `enabled` parameter.
