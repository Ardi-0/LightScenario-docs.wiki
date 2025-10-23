## Lights Hierarchy

**Location**: Second panel (below Main Panel)

View and manage all lights in your scene, organized by collections with full visibility and render controls.

## Hierarchy Overview

<img width="425" height="283" alt="Light_Hierarchy_Overview" src="https://github.com/user-attachments/assets/0a74211c-d203-422d-a8c7-d8f3b32c36e1" />

The hierarchy shows:
- **Total light count** or scenario-specific count
- **Visibility toggles** for all lights
- **Collections** with nested structure
- **Individual lights** with detailed controls

## Light Count Display

#### Normal Mode
- Shows: "Total: X lights"
- Counts all lights in scene

#### Scenario Mode
- Shows: "Scenario: X/Y lights"
- X = lights in active scenario
- Y = total lights in scene

## Global Visibility Controls

Located in the header row, these buttons affect ALL lights.

<img width="425" height="242" alt="Light_Hierarchy_global_settings" src="https://github.com/user-attachments/assets/7c86c9aa-2a1d-4857-86e1-a770671a5415" />

#### Hide/Show All Lights (Viewport)

- **Icon**: Eye icon (👁️)
- **Hide All**: Click when eye icon is open (HIDE_OFF)
- **Show All**: Click when eye icon is closed (HIDE_ON)
- Affects viewport visibility only
- Does not affect rendering

#### Enable/Disable All Lights (Render)

- **Icon**: Camera icon (📷)
- **Disable All**: Click when camera icon is normal
- **Enable All**: Click when camera icon is red/disabled
- Affects rendering only
- Does not affect viewport visibility

## Scenario Mode Indicator

When in Scenario Mode, you'll see a highlighted box:

<img width="417" height="69" alt="Light_Hierarchy_Scenario_00" src="https://github.com/user-attachments/assets/25fc76ce-a040-4860-86e1-69e6e6029e93" />

#### Scenario Info Box
- **Title**: "Scenario: [Name]"
- **Icon**: Automatically chosen based on name:
  - Sun icon: Day, Sun, Morning
  - Light icon: Night, Moon, Dark
  - Area icon: Sunset, Dawn, Dusk
  - Spot icon: Studio, Key, Fill
  - Scene icon: Other names
- **Active indicator**: Red recording dot on the right

#### Exit Scenario Mode Button
- **Location**: Inside scenario info box
- **Color**: Red (alert style)
- **Action**: Exits scenario mode, shows all lights
- **Shortcut**: Also available in Lighting Scenarios panel

## Collections in Hierarchy

Collections are shown with:
- **Collection icon**: Color-coded if collection has color tag
- **Chevron** (▶/▼): Click to expand/collapse
- **Light count**: Number of lights in collection
- **Nested structure**: Shows parent-child relationships

#### Expanding Collections

1. **Click the collection row** to expand/collapse
2. **Chevron icon** shows expansion state:
   - ▶ (right): Collapsed
   - ▼ (down): Expanded
3. **Nested collections** respect parent state
4. State is remembered during session

## Individual Light Controls

Each light in the hierarchy shows:

<img width="429" height="486" alt="Light_Hierarchy_Light_settings" src="https://github.com/user-attachments/assets/cdcbd4b8-f539-4703-a99b-ea5090e1659a" />

#### Light Information
- **Light name**: Click to select
- **Light type icon**: Point, Sun, Spot, or Area
- **Color indicator**: Current light color
- **Energy value**: Current power/strength

#### Light Actions

**Selection**
- **Click light name**: Select light in viewport
- **Shift+Click**: Add to selection
- Selected light highlighted in hierarchy

**Visibility (Eye Icon)**
- **Click eye icon**: Toggle viewport visibility
- **Hidden**: Dimmed eye icon
- **Visible**: Normal eye icon
- Per-light control, independent of global toggle

**Render (Camera Icon)**
- **Click camera icon**: Toggle render visibility
- **Disabled**: Red camera icon
- **Enabled**: Normal camera icon
- Per-light control, independent of global toggle

**Delete**
- **Trash icon**: Delete the light
- **No confirmation**: Light is immediately deleted
- **Cannot undo**: Be careful with this action

**Fast Edit Mode**
- **Pencil icon**: Enter fast edit mode for this light
- Opens modal editing interface
- See "Fast Light Editing" documentation for details

## Scenario Filtering

In Scenario Mode, the hierarchy automatically filters:

<img width="422" height="151" alt="Light_Hierarchy_Scenario" src="https://github.com/user-attachments/assets/97f96240-64a3-499b-bf01-8452b395b220" />

- **Shows only** lights belonging to active scenario
- **Hides** collections with no scenario lights
- **Updates** when switching scenarios
- **"No collections with lights in '[Scenario]'"** message if empty

## Empty Hierarchy Messages

#### No Lights in Scene
- Message: "No lights in scene"
- Suggestion: "Start by adding lights with the buttons above!"

#### No Lights in Scenario
- Message: "No lights used in '[Scenario Name]'"
- Suggestion: "Add lights and set energy > 0 or switch to another scenario"

## Hierarchy Tips

- **Use collections** to organize lights logically
- **Color code collections** for visual organization
- **Name lights descriptively** for easy searching
- **Hide unused lights** to reduce viewport clutter
- **Use scenarios** to manage complex lighting setups

---
