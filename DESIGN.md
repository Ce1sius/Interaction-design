# PathMate Design System

## Current Direction

PathMate 当前不是早期暖色任务看板，而是一个冷色调、学习工作台式的 iOS App。视觉方向可以概括为：**Cool Frosted Learning Workspace**。

- 产品感觉：安静、清晰、可检查、面向真实学习流程。
- 主视觉：浅蓝灰背景、白色或近白抬升面、细线描边、轻阴影、少量蓝/靛/青色渐变。
- 信息密度：比营销页更紧凑，像一个日程与课程学习工具，而不是宣传页面。
- 操作优先：每个页面打开后直接进入可用功能，不做大面积空洞介绍。
- AI/Mate：作为全局环境助手存在，强调轻量提示和学习辅助，不抢占主流程。

## Color System

颜色以 `PMColor` 为唯一来源。不要在页面里随意新增相近蓝灰色；确实需要新增时，先判断能否复用以下 token。

### Base Colors

- `canvas`: light `#F8FAFC`, dark `#020617`
- `softCanvas`: light `#EFF4F8`, dark `#050A18`
- `surface`: light `#E8EEF5`, dark `#0F172A`
- `surfaceRaised`: light `#FFFFFF`, dark `#111827`
- `parchment`: light `#FBFDFF`, dark `#111827`
- `hairline`: light `#D8E0EA`, dark `#1E293B`
- `strongHairline`: light `#B8C4D2`, dark `#334155`

### Text Colors

- `ink`: light `#111827`, dark `#F8FAFC`
- `charcoal`: light `#1F2937`, dark `#E5EDF6`
- `slate`: light `#536170`, dark `#CBD5E1`
- `steel`: light `#7B8794`, dark `#94A3B8`
- `muted`: light `#A9B6C6`, dark `#64748B`

Use `ink` for screen-level headings, `charcoal` for card titles and important labels, `slate` for explanatory body text, `steel` for metadata, and `muted` for chevrons or low-priority icons.

### Accent Colors

- `primary`: `#2563EB`
- `primaryPressed`: `#1D4ED8`
- `linkBlue`: `#2563EB`
- `studyIndigo`: `#5E6AD2`
- `studyIndigoPressed`: `#4651B8`
- `agent`: `#0EA5E9`
- `agentPressed`: `#0284C7`
- `course`: `#FF453A`
- `assignment`: `#FFCC00`
- `review`: `#22C55E`
- `personal`: `#2563EB`
- `goal`: `#06B6D4`
- `conflict`: `#FF453A`
- `warning`: `#FF9F0A`
- `success`: `#30D158`

Blue is the default action color. Cyan is for Mate, generated learning content, backend sync, and AI-related affordances. Warm colors are semantic only: conflict, warning, assignment, success, and Mate's character glow.

## Backgrounds And Surfaces

### Page Background

All main SwiftUI pages should use `.pathPageBackground()` unless there is a strong reason not to.

The current page background is not flat white. It layers:

- `PMColor.softCanvas`
- a diagonal gradient from `agent.opacity(0.12)` to `canvas.opacity(0.96)` to `primary.opacity(0.06)`

This produces a cold, lightly frosted canvas. Do not replace it with beige, cream, coral, or a heavy purple/blue marketing gradient.

### Standard Card

Use `.pathCardStyle(cornerRadius: 14)` for practical framed content:

- fill: `PMColor.surfaceRaised`
- radius: 14 by default
- border: `PMColor.hairline`, 1 pt
- shadow: dark blue-black at 8% opacity, radius 16, y 8

Use this for calendar grids, agenda cards, timetable containers, compact details, and functional rows.

### Premium Card

Use `.pathPremiumCard(cornerRadius: 16)` for page headers, major course cards, task cards, suggestion cards, and important learning panels:

- fill: `PMColor.parchment`
- top-left overlay gradient: white 72%, primary 6%, agent 4%
- gradient stroke: white 82%, hairline, agent 18%
- shadow: dark blue-black at 9% opacity, radius 22, y 12

Premium cards may look polished, but they should still be compact and functional. Do not nest premium cards inside other premium cards.

## Typography

Use SwiftUI system fonts only. Do not introduce web display fonts.

- Large page/header title: 29-30 pt, semibold or bold.
- Major section heading: 22-26 pt, semibold or bold.
- Card title: 17-19 pt, semibold or bold.
- Course/card body: 13-15 pt, regular or medium.
- Metadata: 12-14 pt, regular or medium.
- Button text: 12-16 pt, semibold or bold depending on size.
- Bottom tab and system navigation: keep native SwiftUI behavior.
- Letter spacing stays `0`.

Chinese text should wrap when it explains something. Use `lineLimit`, `minimumScaleFactor`, and `fixedSize(horizontal:false, vertical:true)` only where the current code already does: chips, buttons, compact headers, and long explanatory copy.

## Layout

- Main screen padding: 16 pt.
- Header card padding: 16-18 pt.
- Major vertical screen gap: 14-18 pt.
- Dense component gap: 8-12 pt.
- Card radius: 14-18 pt for current UI; buttons and chips use 10-14 pt or capsule.
- Minimum normal tap target: 44 pt.
- Mate minimized affordance is visually 40 pt but keeps a 48 pt touch frame.
- Prefer `ScrollView` + `VStack(alignment: .leading)` for page structure.
- Use full-width page backgrounds; cards frame content, not entire page sections.
- Use hairlines and spacing before adding extra card layers.

Avoid decorative outer cards, nested cards, oversized hero blocks, and explanatory marketing sections.

## Navigation

The active bottom tabs are:

- `接下来`: next 24 hours, current task, upcoming tasks, Agent suggestions.
- `日程`: calendar, selected-day agenda, add event, today action, weekly timetable entry.
- `学业`: course list, import/add course, course detail, courseware, course aid, dynamic mind map.
- `设置`: profile, appearance, goals/habits, data controls, Mate demo entry.

Do not add a bottom `任务` or `图谱` tab unless the information architecture is intentionally redesigned. Mind-map learning is contextual and currently enters from `学业 -> 辅学`.

`ContentView` wraps completed onboarding content in one `MateOverlayContainer`. Do not create additional Mate overlay instances inside pushed pages.

## Core Components

### PathButton

Use `PathButton` for full-width primary and secondary actions.

- min height: 44 pt
- horizontal padding: 14 pt
- radius: 10 pt
- font: 15 pt semibold
- primary background: linear gradient `primary -> primaryPressed`
- primary shadow: `primary.opacity(0.2)`, radius 12, y 6
- secondary background: `surfaceRaised`, border `strongHairline`
- loading state: `ProgressView` tinted to foreground
- press state: 0.98 scale with short spring

### IconButton

Use `IconButton` for compact toolbar-like actions inside custom headers.

- frame: 42 x 42
- shape: circle
- icon: 18 pt semibold, `PMColor.primary`
- fill: `PMColor.parchment`
- border: `PMColor.hairline`
- shadow: `agent.opacity(0.11)`, radius 12, y 6

### TagChip

Use `TagChip` for categories, term labels, status, difficulty, priority, and custom course tags.

- font: 12 pt semibold
- horizontal padding: 9 pt
- vertical padding: 5 pt
- shape: capsule
- fill: `tint.opacity(0.12)`
- stroke: `tint.opacity(0.2)`

Course custom tags should remain small and editable-looking. Do not make tags into large buttons.

### InfoBox

Use `InfoBox` for scoped explanation or warnings.

- radius: 12 pt
- padding: 12 pt
- fill: `tint.opacity(0.08)`
- left rail: 3 pt capsule, `tint.opacity(0.7)`
- title: 14 pt semibold
- message: 13 pt

### Toast

`ToastBanner` is top-aligned, safe-area-aware through page layout, and short-lived.

- fill: `PMColor.parchment`
- radius: 12 pt
- border: `PMColor.hairline`
- shadow: `agent.opacity(0.14)`, radius 18, y 8
- text: 14 pt semibold, max two lines

Toasts should report real results: saved, deleted, downloaded, sync failed, session expired, or backend details. Do not cover Mate and navigation controls at the same time.

## Screen Rules

### Onboarding

Onboarding appears before the main tabs.

- Start with a launch page, then move through a compact setup flow.
- Use `PMColor.softCanvas` and the same cool card system.
- Step header uses 24 pt semibold title and 13 pt progress text.
- Profile fields use raised white inputs with search suggestions.
- Choice grids use adaptive cards, primary fill when selected.
- Step transitions slide/fade in the direction of navigation.
- Course import options must explain real paths: academic system login, file import, manual course entry.

### Next Up

`NextUpView` is a near-term dashboard, not a full task manager.

- Header: premium card with blue/cyan icon circle, 29 pt title, school/goal metadata, term chip.
- Main content is limited to current or next task plus the next 24 hours.
- Focus section uses a `CountdownFocusCard` with time, place, progress, and status.
- Later tasks use `TaskCard`, with colored vertical rail by task kind.
- Agent suggestions use `SuggestionCard` and must expose reason, affected task, proposed schedule, accept, modify, reject.
- Regenerate uses a full-width `PathButton` with loading state.

### Schedule

`ScheduleView` is the calendar home base.

- Header: premium card, 30 pt month title, 14 pt selected-day summary, term chip.
- Header actions: circular plus, capsule Today, circular timetable icon.
- Calendar lives in `MonthCalendarView` with seven columns.
- Calendar can collapse to the selected week or expand to month by tap/drag.
- Selected date uses primary blue circular highlight.
- Dates use colored dots for task categories.
- Day agenda cards show task title, time, location, type color, and chevron.
- The timetable icon pushes `CourseTimetableView`; it should not toggle an inline table.

### Weekly Timetable

`CourseTimetableView` is a dedicated page.

- Background: `PMColor.softCanvas`.
- Header title: 30 pt bold; term metadata: 14 pt medium.
- Grid is horizontally scrollable, with fixed time axis and seven weekday columns.
- Course blocks are filled rectangles colored by task kind, with white title and location.
- Container uses `pathCardStyle(cornerRadius: 18)`.

### Academics

`AcademicsView` is the entry point for course learning.

- Header: premium card with 58 pt rounded square icon using `agent -> primary` gradient.
- Primary action: import course schedule.
- Toolbar plus menu contains import and add single course.
- Course list uses `CourseCard`.
- Each course card shows icon, course title, teacher/location metadata, weekday/time, goal relation, and tags.
- `辅学` action is a cyan gradient capsule and opens `AlgorithmMindMapScreen`.
- Add course todo is a secondary `PathButton`.

### Course Detail

Course detail keeps learning actions related but separated.

- Use stacked premium cards for tags, courseware summary, weekly homework, key knowledge, and Agent review suggestion.
- Homework highlight uses warning tint softly, not a loud alert block.
- Knowledge grid uses small cards with `surface` fill and primary arrow icon.
- Courseware summary links to `CourseMaterialsView`.
- Review generation uses Agent/sparkles language and stays concise.

### Course Materials

Course materials are real resource management, not static placeholders.

- Sync card uses premium style and an `icloud.and.arrow.down.fill` icon.
- Sync action shows loading and disables repeated taps while active.
- Material rows show title, metadata, preview/download actions, and loading state.
- Download and preview errors are surfaced through toasts using the actual localized error.
- In `CourseMaterialsView`, preview may open as a QuickLook sheet.
- In `AlgorithmMindMapScreen`, courseware preview must remain inline inside the resource window.

### Dynamic Mind Map

The mind map is a working canvas.

- `AlgorithmMindMapScreen` has a resource header, divider, and lower learning area.
- Resource header uses a compact segmented picker: `课件` / `回放`.
- Resource media panel uses a dark blue gradient from `#172033` to `#1E3A8A` in light mode and dark slate values in dark mode.
- Resource header can collapse to a 12 pt radius compact bar.
- Courseware chips are horizontal and show preview/download actions.
- Inline preview height expands the resource window to 260 pt and keeps a visible close/back-to-courseware control.
- Mind-map area has a minimum height of 360 pt and horizontal page padding of 16 pt.
- Confirm-learning button is full width, primary blue, 14 pt vertical padding, radius 14.

`MindMapCanvasView` visual rules:

- background: `PMColor.parchment`
- radius: 18 pt
- border: gradient white/hairline/agent
- shadow: `agent.opacity(0.1)`, radius 20, y 10
- canvas includes subtle blue/cyan glows and 42 pt grid lines at low opacity
- pan and pinch are supported
- focused edges are thicker, brighter, and have a soft halo
- unfocused branches fade rather than disappear

Node rules:

- selected node: gradient `primary -> agent`, white text, stronger border, larger shadow
- focused unselected node: parchment fill, primary-tinted border
- unfocused node: `surface.opacity(0.86)`, lower opacity
- level dot colors: root primary, first level success, second level warning, deeper goal cyan
- expandable nodes show a chevron-circle icon
- node text is 14 pt, one line, compact width 92-132 pt

Backend-generated states must be visible. Loading, expansion, HTTP errors, malformed trees, and upload failures should produce real status or toast feedback. Never silently present fake success as if it came from courseware.

### Knowledge Detail And Practice

`KnowledgeDetailPanel` is the focused study state after selecting a node.

- Use a premium card as the main panel.
- Header uses 22 pt semibold title, path metadata, and detail tags.
- Related nodes and resources use adaptive grids with small tinted cards.
- Learning sections include explanation, common mistakes, examples, practice, answer/analysis, and source context when available.
- Practice resource detail is a full overlay/page on `pathPageBackground`, not a nested modal inside the card.
- Record/completion buttons may use agent cyan fill when active.

## Mate Agent

Mate is a global floating companion implemented by `MateOverlayContainer` and `MateFloatingView`.

### Placement And Layering

- One global overlay wraps `MainTabView`.
- Mate z-index is above normal content.
- Expanded menu uses a transparent tap-catcher to collapse on outside tap.
- Default normal position snaps to left or right edge with 16 pt edge padding.
- Default starting position is near bottom-right, above the tab bar area.
- Minimized position is top-left, just below the safe area, using a 48 pt touch frame.
- Do not add a second Mate instance inside a pushed page or sheet.

### Sizes

Current metrics:

- normal: 78 pt
- expanded: 96 pt
- minimized visual size: 40 pt
- minimized touch frame: 48 pt
- celebration: 142 pt
- menu button: 48 pt
- menu radius: 82 pt
- bottom padding: 100 pt
- snap animation: response 0.42, damping 0.72

### Visual Treatment

Mate is the main exception to the otherwise cold palette.

- Character sits in a warm yellow circular glow.
- Character circle gradient: `#FFF6B8 -> #FFFDF0`
- Glow shadow: `#FFCC00`, 18-38% depending on state
- Action menu buttons are circular `ultraThinMaterial`, white stroke, warm brown icon `#7B5A00`
- Thinking state shows three small blue dots above the character.

Asset rules:

- minimized adult: `MateAdultSleep`
- minimized child: `MateChildSleep`
- schedule planning adult: `MateAdultThink`
- schedule planning child: `MateChildTilt`
- tapped/completed states use wink/pose/peace/laugh assets through `MateAssetResolver`

### Motion And Interaction

- Mate supports drag, edge snapping, tap-to-menu, minimize, restore, idle floating/tilt/breathe, and event reactions.
- Respect `accessibilityReduceMotion`: use short ease-out motion instead of idle/large spring movement.
- Dragging slightly scales and rotates the character.
- Completing tasks or planning can move Mate upward briefly.
- Mate should never permanently cover primary navigation, back buttons, or full-width action buttons.

## Motion

Use short, purposeful SwiftUI springs.

- Button press: response around 0.18.
- Calendar date selection: response around 0.22-0.28.
- Header collapse/expand: response around 0.30.
- Mind-map selection and focus: response around 0.34-0.42.
- Toast transition: response around 0.25.
- Mate snap: response 0.42, damping 0.72.

Avoid abrupt sheet swaps for inline learning flows. The courseware preview, mind-map expansion, and knowledge detail should preserve spatial continuity.

## Accessibility And Responsiveness

- Keep tap targets at 44 pt or larger unless the visual affordance has a larger invisible touch frame.
- Use native SwiftUI controls for tabs, navigation, menus, segmented pickers, sheets, QuickLook, and file import.
- Respect light, dark, and follow-system appearance from `AppearanceMode`.
- Respect reduced motion for Mate and large animated transitions.
- Use SF Pro/system fonts and avoid viewport-scaled text.
- Long labels in chips/buttons should use one line with `minimumScaleFactor`; explanatory Chinese text should wrap.
- Do not rely on color alone for critical state: include text, icon, progress, or toast.

## Implementation Map

- Theme tokens, card styles, page background: `app1/PathMateTheme.swift`
- Shared components: `app1/PathMateComponents.swift`
- Main tabs, onboarding, schedule, academics, settings, course detail, materials, timetable, sheets: `app1/PathMateScreens.swift`
- Dynamic mind map screen and backend loading: `app1/AlgorithmMindMapScreen.swift`
- Mind-map canvas rendering and node states: `app1/MindMapCanvasView.swift`
- Knowledge detail and practice overlay: `app1/KnowledgeDetailPanel.swift`
- Mate overlay, character, menu, metrics, assets, events: `app1/Features/Mate`
- Course and task models: `app1/PathMateModels.swift`
- Learning material import/download/session errors: `app1/ZJUTimetableImportService.swift`

## Safety And Data Rules

- API keys must never be bundled into the iOS app.
- School login/session behavior should stay in service boundaries and expose session-expired messages.
- Courseware sync, download, preview, and backend mind-map generation must show loading and error states.
- Different courses must not share generated courseware context accidentally.
- Generated mind-map nodes should retain course/source context when available.
- Sample/mock data is acceptable for prototype fallback only; do not label it as real backend output.

## Anti-Patterns

- Do not restore warm beige/cream pages as the dominant app background.
- Do not add oversized landing-page heroes inside the app.
- Do not make every section a decorative card; use spacing and hairlines first.
- Do not nest premium cards.
- Do not add a bottom `图谱` tab unless the route is redesigned.
- Do not open courseware as a detached preview when the user is inside the course aid page.
- Do not hide backend failures behind mock mind maps.
- Do not duplicate Mate overlays across navigation pushes.
- Do not use coral/orange as the primary action color.
- Do not replace system controls with custom controls unless the current code has a clear reason.
- Do not place local credentials, cookies, tokens, or API keys in frontend code.

