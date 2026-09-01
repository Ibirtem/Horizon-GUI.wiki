# Horizon GUI — Technical Reference & Architecture Specification

## 1. System Overview
**Horizon GUI** is a declarative UI compilation framework for Unity and VRChat (UdonSharp).
* **Core Paradigm:** Web-like authoring (HTML-like markup + CSS) compiled entirely into a native Unity UI hierarchy (`uGUI` + `TextMeshPro`) during Editor-time.
* **Performance Profile:** Zero runtime parsing overhead. The compiled output consists of static GameObjects, baked layout components, pre-calculated 9-slice sprites, and wired UnityEvents.
* **Binding & Interop:** Dependency Injection (DI) and event wiring via reflection in Editor-time using `u-*` attributes, eliminating manual Inspector assignment.

---

## 2. Compilation Pipeline

```
[HTML Template] -> HorizonMarkupParser -> AST (HorizonNode tree)
                                              |
[CSS Stylesheet] -> HorizonCSSParser  -> Computed Styles (Cascaded)
                                              |
                                     HorizonCompiler
                                              |
     +----------------------------------------+----------------------------------------+
     |                                        |                                        |
[Visual Construction]               [Dependency Injection]                    [Channel Routing]
- Tag Handlers (Factory)            - Public field scanning via `u-bind`      - `h-view` / `h-change` mapping
- 9-Slice Multiplier Calculation    - UnityEvent linking via `u-click`        - HorizonChannelController spawn
- TextMeshPro & Layout Groups       - Service Injection (AvatarManager)       - HorizonEventCaller wiring
     |                                        |                                        |
     +----------------------------------------+----------------------------------------+
                                              |
[Finalization]: LayoutRebuilder.ForceRebuild -> BoxCollider Auto-Sizing -> VRCUiShape Attachment
```

1. **Markup Tokenization (`HorizonMarkupParser`):** Strips HTML comments, parses tags, attributes, and text nodes into an AST (`HorizonNode`).
2. **Style Resolution (`HorizonCSSParser`):** Parses CSS rules, removes comments, and resolves specificity:
   ```
   User-Agent Defaults < Tag < Parent Context (.cls tag) < Class (.cls) < ID (#id) < Inline (style="...")
   ```
3. **Hierarchy Assembly (`HorizonCompiler`):** Recursively builds GameObjects via `HorizonTagRegistry`, calculates procedural border-radius slice scaling via `pixelsPerUnitMultiplier`, and builds channel switching logic.
4. **Dependency Injection & Wiring:** Scans target `UdonSharpBehaviour` scripts on the root object, matches serialized/public field names to `u-bind`, and registers persistent `UnityEvent` listeners for `u-click`.
5. **Physics & Bounds Finalization:**
   - Forces layout evaluation via `LayoutRebuilder.ForceRebuildLayoutImmediate`.
   - Iterates through all `Selectable` components (`Button`, `Toggle`) and synchronizes their `BoxCollider` size to matching `(rect.width, rect.height, 10f)`.
   - Attaches root interaction trigger `BoxCollider(size.x, size.y, 25f)` and `VRCUiShape` to the Canvas root to enable VRChat UI laser/touch pointer events.

---

## 3. Markup Tag Reference

| Tag | Handler | Compiled Unity Structure | Supported Attributes & Behavior |
| :--- | :--- | :--- | :--- |
| `<view>`, `<div>`, `<section>`, `<container>` | `ContainerTagHandler` | `RectTransform`, `Image` (optional), `HorizontalLayoutGroup` / `VerticalLayoutGroup` | Flex layout container based on `flex-direction`. |
| `<text>`, `<h1>`, `<h2>`, `<p>`, `<label>` | `TextTagHandler` | `TextMeshProUGUI` | `h-version`: Automatically substitutes `{v}` with version from `package.json`. |
| `<button>` | `ButtonTagHandler` | `Button`, `Image` (sliced), child `Interaction_Overlay` (`Image`, `LayoutElement.ignoreLayout=true`) | Interactive button with a transparent hover/pressed overlay layer. |
| `<input type="text">` | `InputTagHandler` | `TMP_InputField`, 9-slice `Image` background, child `Viewport`, `Text`, and `Placeholder` | `value`, `placeholder`, `readonly`. |
| `<input type="range">` | `InputTagHandler` | `Slider`, `Image` track background, child `Handle Slide Area` & `Handle` | `min`, `max`, `value`. |
| `<toggle>` | `ToggleTagHandler` | `Toggle`, `HorizontalLayoutGroup`, child `Background` (`Image`) and `Checkmark` (`Image`) | Text content inside tag is compiled into a label beside the switch. |
| `<icon>`, `<img>` | `IconTagHandler` | `Image` (standard) or `RawImage` (`raw` attribute present) | `src`: Filename/path resolved via `HorizonResourceMap` (checks explicit `overrides` first, then scoped `searchFolders`, then global project fallback).<br>`raw`: Instantiates `RawImage` with `Horizon/UI/Rounded RawImage` material for dynamic textures (avatars/webcams). |
| `<hr>` | `SeparatorTagHandler` | Container `RectTransform`, inner `Visual_Line` (`Image`) | Horizontal divider. Styles: `height`, `padding`, `background-color`. |
| `<scroll>` | `ScrollTagHandler` | Root `ScrollRect`, child `Viewport` (`RectMask2D`), `Content` (`VerticalLayoutGroup` + `ContentSizeFitter`), `Scrollbar` (`Scrollbar`) | Vertical scrolling viewport with auto-hiding scrollbar. |
| `<h-grid>` | `GridTagHandler` | Container `GridLayoutGroup`, `HorizonDataGrid`, object-pooled slot instances with `HorizonSmartSlot` | `pool` (pool size, default 64), `cell-w`, `cell-h`, `spacing`.<br>First child node is extracted as the template prototype. |

---

## 4. Attributes & Directives

### Binding & Logic Directives (`u-*`)
* `u-bind="VariableName"`:
  * **Standard Nodes:** Binds the created component to a matching field on any sibling/child `UdonSharpBehaviour`. Supports: `GameObject`, `Transform`, `RectTransform`, `TextMeshProUGUI`, `Slider`, `Toggle`, `Button`, `Image`, `RawImage`, `HorizonDataGrid`.
  * **Inside `<h-grid>` Template:** Bakes binding keys (`textKeys`, `imageKeys`, `rawKeys`) into `HorizonSmartSlot` for fast runtime data updates.
* `u-click="MethodName"`:
  * On `button`: Wires `Button.onClick` -> `UdonBehaviour.SendCustomEvent(MethodName)`.
  * On `toggle`: Wires `Toggle.onValueChanged` -> `UdonBehaviour.SendCustomEvent(MethodName)`.
  * On `input[type="range"]`: Wires `Slider.onValueChanged` -> `UdonBehaviour.SendCustomEvent(MethodName)`.
  * On `<h-grid>`: Sets `targetCallback` and `callbackEventName = MethodName`. Passes selected data ID through `_lastEventInt`.

### Routing & Navigation Directives (`h-*`)
* `h-view="ChannelName:PageID"`: Registers container as a view in `ChannelName`. At runtime, only the active `PageID` is enabled (`SetActive(true)`), while all others are hidden.
* `h-change="ChannelName:TargetID"`: Turns a button into a router switch. Automatically generates a `HorizonEventCaller` targeting the corresponding `HorizonChannelController`.
* `h-version`: Interpolates the package version string (`vX.Y.Z`) into the text element.
* `ignore-layout`: Adds `LayoutElement.ignoreLayout = true` and stretches anchors to `(0,0) -> (1,1)`. Used for overlay layers and modal windows.

---

## 5. CSS Styling Engine Reference

### Supported Properties & Unit Handling
* **Unit System (`StyleUnitType`):**
  * `px` *(e.g., `100px`, `12`)*: Fixed absolute sizing in canvas pixels.
  * `%` *(e.g., `100%`, `50%`, `33.3%`)*: Proportional flex weight. Inside layout groups, compiled into `LayoutElement.flexibleWidth = value / 100` with `preferredWidth = -1` to guarantee equal and symmetrical multi-column division.
  * `auto`: Unsets rigid dimension constraints, delegating sizing to content or layout controllers.

* **Layout & Flexbox:**
  * `flex-direction`: `row` (`HorizontalLayoutGroup`) | `column` (`VerticalLayoutGroup`, default).
  * `flex`: Shorthand supporting single weights (`flex: 1`) and standard CSS tuples (`flex: 1 1 0`).
  * `flex-grow`: Sets `LayoutElement.flexibleWidth` (in rows) or `flexibleHeight` (in columns).
  * `gap`, `spacing`: Sets `LayoutGroup.spacing` (px).

* **Box Model & Sizing:**
  * `width`, `height`: Sets `LayoutElement.minWidth` / `preferredWidth` and `minHeight` / `preferredHeight` (for `px`), or `flexibleWidth` / `flexibleHeight` (for `%`).
  * `min-width`, `min-height`: Sets explicit lower bounds via `LayoutElement.minWidth` / `minHeight`.
  * `padding`: Full CSS shorthand support: 1 value (`all`), 2 values (`V H`), 3 values (`T H B`), and 4 values (`T R B L`).
  * `padding-top`, `padding-bottom`, `padding-left`, `padding-right`: Explicit directional overrides.

* **Flex Alignment & Stretching:**
  * `align-items`: `stretch` (default), `center`, `flex-start`, `flex-end`.
    * When `stretch`: Automatically enables cross-axis expansion (`childControlWidth` + `childForceExpandWidth` on columns; `childControlHeight` + `childForceExpandHeight` on rows).
  * `justify-content`: `flex-start` (default), `center`, `flex-end`.
  * *Alignment Mapping:* `align-items` and `justify-content` are mathematically resolved into the corresponding 2D `TextAnchor` (`UpperLeft`, `MiddleCenter`, `UpperCenter`, etc.) without manual offset tweaking.
* **Visual & Borders:**
  * `background-color`: Supports Hex (`#RGB`, `#RGBA`, `#RRGGBB`, `#RRGGBBAA`).
  * `border-radius`: Dynamically scales the 128x128 9-slice procedural background sprite by computing:
    ```
    pixelsPerUnitMultiplier = 64.0 / targetRadius
    ```
* **Typography (TextMeshProUGUI):**
  * `color`: Hex color.
  * `font-size`: Font size in points/pixels.
  * `text-align`: `left`, `center`, `right`.
  * `font-style`: `bold`, `italic`, `normal`.

---

## 6. Runtime Core Architecture & APIs

### `HorizonGUIManager` (`UdonSharpBehaviour`)
Root system coordinator.
* `logicScripts: UdonSharpBehaviour[]`: Registry of all discovered user modules.
* `OpenTab(int index)`: Dispatches `OnShow` to `logicScripts[index]` and `OnHide` to all others.
* `ToggleOverlay(bool show)` / `CloseOverlay()`: Manages visibility of `overlayContainer`.

### `HorizonDataGrid` (`UdonSharpBehaviour`)
High-performance pooled grid for collections, player lists, and inventories.
* `slotPool: HorizonSmartSlot[]`: Fixed array of pre-instantiated UI slots.
* `itemsPerPage: int`: Number of items rendered per page.
* `LoadData(int[] ids, string[] names, Sprite[] icons)`: Populates dataset and resets to page 0.
* `NextPage()` / `PrevPage()`: Page traversal logic.
* `viewUpdateListener: UdonBehaviour`, `onViewUpdateEvent: string`: Notification callback triggered on dataset refresh or pagination.

### `HorizonSmartSlot` (`UdonSharpBehaviour`)
Controller attached to each pooled grid slot.
* `currentDataId: int`, `slotIndex: int`: Current slot metadata.
* `SetText(string key, string value)`: Updates bound `TextMeshProUGUI` targets.
* `SetImage(string key, Sprite value)`: Updates bound `Image` targets (auto-toggles `activeSelf`).
* `SetRawTexture(string key, Texture value)`: Updates bound `RawImage` targets (auto-toggles `activeSelf`).

### `HorizonAvatarManager` (`UdonSharpBehaviour`)
On-demand player headshot rendering service (Photobooth).
* **IK Sync Architecture:** Uses a state machine inside `PostLateUpdate` to await VRChat native culling and IK updates on Layer 18 (`MirrorReflection`) before capturing.
* **Targeting:** Calculates head center using `HumanBodyBones.Neck` with `neckToFaceOffset` to avoid head-bone mesh/accessory distortion.
* `RegisterRequest(int slotIndex, int playerId, bool transparentBackground)`: Queues a player portrait render task.
* `GetTexture(int slotIndex): RenderTexture`: Returns the rendered portrait texture for a slot.
* `ClearRequest(int slotIndex)`: Frees the slot render binding.

### `HorizonChannelController` & `HorizonEventCaller` (`UdonSharpBehaviour`)
Automated UI view routers.
* `HorizonChannelController.Switch(string targetId)`: Activates the view whose ID matches `targetId` and disables all other views registered to the channel.
* `HorizonEventCaller.OnClick()`: Intermediate event dispatcher for Udon buttons to pass string/int payloads to the controller.

---

## 7. Shaders & Visual Pipeline

### `Horizon/UI/Glass Blur`
Used on `Glass_Layer` behind UI windows. Uses GrabPass with a 12-sample Golden Angle spiral kernel.
* `_BlurSize` *(Range 0..20, Default: 8.0)*: Radius of the screen-space blur sampling kernel.
* `_Color` *(Color, Default: 1, 1, 1, 0.2)*: Tint and opacity applied over the blurred backdrop.
* `_ClipRect` *(Vector4)*: Automatically set by `UnityGet2DClipping` for `RectMask2D` clipping support.
* **Stencil Buffer:** Fully supports standard Unity UI masking (`_Stencil`, `_StencilComp`, `_StencilOp`).

### `Horizon/UI/Rounded RawImage`
Used for non-sliced dynamic textures (`RawImage`) such as real-time player avatar headshots.
* `_Radius` *(Range 0..0.5, Default: 0.5)*: Corner rounding radius calculated via Signed Distance Field (SDF `sdRoundedBox`).
* `_EdgeSoftness` *(Range 0..0.05, Default: 0.01)*: Anti-aliasing threshold across the SDF boundary.
* **Stencil & Clipping:** Respects `UnityGet2DClipping` and Canvas Stencil masks.

## 8. Custom Module Contract & Lifecycle

```csharp
using UdonSharp;
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using BlackHorizon.HorizonGUI;
using BlackHorizon.HorizonGUI.Services;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class MyCustomModule : UdonSharpBehaviour
{
    [Header("Injected UI References (via u-bind)")]
    public TextMeshProUGUI StatusLabel; // u-bind="StatusLabel"
    public Slider VolumeSlider;        // u-bind="VolumeSlider"
    public HorizonDataGrid ItemGrid;   // u-bind="ItemGrid"

    [Header("Auto-Injected Singletons")]
    public HorizonAvatarManager avatarManager;

    [System.NonSerialized] public int _lastEventInt; // Payload receiver for grid clicks

    /// <summary>
    /// Invoked in Editor-time during compilation. 
    /// Used to bake initial states, default text, or listeners before uploading.
    /// </summary>
    public void OnHorizonBuild()
    {
        if (StatusLabel != null) StatusLabel.text = "Ready";
    }

    /// <summary>
    /// Triggered by HorizonGUIManager when this module's tab becomes active.
    /// </summary>
    public void OnShow()
    {
        // Refresh dynamic data
    }

    /// <summary>
    /// Triggered by HorizonGUIManager when switching away from this module.
    /// </summary>
    public void OnHide()
    {
        // Halt expensive updates
    }

    /// <summary>
    /// Triggered by UI Button (u-click="OnSubmitClicked").
    /// </summary>
    public void OnSubmitClicked()
    {
        Debug.Log("Button Clicked");
    }
}
```

---

## 9. Minimal Complete Example

### Markup (`Layout.html`)
```html
<div class="window">
    <!-- Sidebar Navigation -->
    <div class="sidebar">
        <button class="nav-btn" h-change="Nav:Home">Home</button>
        <button class="nav-btn" h-change="Nav:Players">Players</button>
    </div>

    <!-- Content Area -->
    <div class="content">
        <!-- Page 1: Home -->
        <div class="page" h-view="Nav:Home">
            <h1 u-bind="StatusLabel">Loading...</h1>
            <button u-click="OnSubmitClicked">Execute Action</button>
        </div>

        <!-- Page 2: Players Data Grid -->
        <div class="page" h-view="Nav:Players">
            <h-grid pool="16" cell-w="64" cell-h="64" spacing="8" u-bind="ItemGrid" u-click="OnPlayerSelected">
                <button class="slot-btn" u-bind="mainButton">
                    <img class="avatar-icon" u-bind="MainIcon" src="user_placeholder.png" />
                    <img raw ignore-layout u-bind="AvatarRaw" />
                </button>
            </h-grid>
        </div>
    </div>
</div>
```

### Stylesheet (`Theme.css`)
```css
.window {
    flex-direction: row;
    width: 900px;
    height: 550px;
    background-color: #161618F2;
    border-radius: 24px;
}

.sidebar {
    width: 160px;
    background-color: #0000004D;
    padding: 16px;
    gap: 12px;
}

.nav-btn {
    height: 44px;
    background-color: #FFFFFF14;
    border-radius: 12px;
    align-items: center;
    justify-content: center;
}

.content {
    flex-grow: 1;
    padding: 24px;
}

.page {
    flex-grow: 1;
    gap: 16px;
}

.slot-btn {
    width: 64px;
    height: 64px;
    background-color: #FFFFFF1A;
    border-radius: 32px;
}

.avatar-icon {
    flex-grow: 1;
}
```