## Keyboard Shortcuts

Quick reference for LightScenario Pro keyboard shortcuts and related Blender shortcuts.

### LightScenario Specific

These shortcuts work when the LightScenario panel is active:

| Shortcut | Action | Context |
|----------|--------|---------|
| *No custom shortcuts* | All actions via buttons | LightScenario uses button-based interface |

**Note**: LightScenario Pro focuses on a button-based interface for clarity and ease of use. All operations are accessible through panel buttons.

### Blender Light Shortcuts

Standard Blender shortcuts useful when working with lights:

#### Adding Lights

| Shortcut | Action |
|----------|--------|
| `Shift + A` | Add menu (Objects → Light) |

**Or use LightScenario's "Add Lights" buttons for faster workflow!**

#### Selection

| Shortcut | Action |
|----------|--------|
| `A` | Select all |
| `Alt + A` | Deselect all |
| `Shift + Click` | Add to selection |
| `Shift + G` | Select similar (by type, collection, etc.) |
| `Ctrl + I` | Invert selection |

#### Working with Lights

| Shortcut | Action |
|----------|--------|
| `G` | Move (grab) |
| `R` | Rotate |
| `S` | Scale |
| `G` + `X/Y/Z` | Move on axis |
| `R` + `X/Y/Z` | Rotate on axis |
| `H` | Hide selected |
| `Alt + H` | Unhide all |
| `M` | Move to collection |
| `Shift + D` | Duplicate |
| `X` | Delete |

#### Viewport

| Shortcut | Action |
|----------|--------|
| `N` | Toggle sidebar (show/hide LightScenario) |
| `T` | Toggle toolbar |
| `Z` | Shading mode pie menu |
| `Numpad 0` | Camera view |
| `Numpad .` | Frame selected |

#### Collections

| Shortcut | Action |
|----------|--------|
| `M` | Link to collection |
| `Shift + M` | Move to collection (remove from current) |
| `Alt + G` | Clear parent |

### Fast Light Editing (EL Integration)

LightScenario Pro includes modal editing for lights with keyboard controls:

**To enter modal edit mode:**
- Click the **pencil icon** next to a light in hierarchy

**While in modal edit mode:**

| Shortcut | Action |
|----------|--------|
| `E` | Adjust energy (mouse move) |
| `R` | Rotate light (mouse move) |
| `C` | Change color (mouse move) |
| `S` | Adjust size/radius (mouse move) |
| `Click` | Confirm adjustment |
| `ESC` | Cancel adjustment |
| `Right Click` | Cancel and exit modal mode |

*See EL documentation for complete modal editing shortcuts*

### Workflow Shortcuts

Recommended keyboard shortcut workflows:

#### Quick Light Setup

1. `Shift + A` → Light → Area (or use LightScenario button)
2. `G` + `Z` + `5` → Move 5 units up
3. `R` + `X` + `90` → Rotate 90° on X axis
4. `Tab` → Properties → Adjust settings

#### Batch Light Management

1. `A` → Select all
2. `Shift + G` → Type → Light
3. *Now use LightScenario's Batch Operations panel*

#### Collection Organization

1. Select lights in viewport
2. `M` → Create new collection
3. *Or use LightScenario's "Collections & Colors" panel*

#### Scenario Workflow

1. Set up lights visually
2. *Use LightScenario's "Save Lighting Scenario" button*
3. Adjust lights for next scenario
4. *Use LightScenario's "Save Lighting Scenario" again*
5. *Switch between scenarios with buttons*

### Custom Shortcut Setup

You can create custom keyboard shortcuts for LightScenario operations:

**To add custom shortcut:**
1. **Edit → Preferences → Keymap**
2. **Search** for operator (e.g., "lightmanager")
3. **Add New** shortcut
4. **Assign** key combination
5. **Save Preferences**

**Recommended custom shortcuts:**
- `Ctrl + Shift + L` → Toggle Minimap
- `Alt + S` → Save Lighting Scenario
- `Ctrl + L` → Quick switch scenario

### Tips for Efficiency

#### Use Number Pad

- **Fast camera switching**: Numpad 1/3/7 for ortho views
- **Frame selection**: Numpad . (period)
- **Camera view**: Numpad 0

#### Combine with LightScenario

**Don't reinvent the wheel:**
- **Use LightScenario buttons** for light-specific operations
- **Use Blender shortcuts** for selection and transformation
- **Best of both worlds**: Fast workflow with clear interface

#### Learn Selection Shortcuts

- `Shift + G` → Select Similar is powerful
- `Ctrl + L` → Select Linked
- `Alt + Click` → Select loop (in edit mode)

---
