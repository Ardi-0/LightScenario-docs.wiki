## 🎬 Lighting Scenarios

**Location**: Third panel (below Lights Hierarchy)

Create and manage multiple lighting setups in one scene. Switch between scenarios instantly without losing your work.

## What are Lighting Scenarios?

Lighting Scenarios allow you to:
- **Save multiple lighting setups** in one Blender file
- **Switch instantly** between Day, Night, Studio, etc.
- **Non-destructive**: Each scenario preserves light settings
- **Blend between scenarios** for smooth transitions
- **Mix scenarios** to combine different lighting setups

## Scenario Management Section

Collapsible section for creating and managing scenarios.

<img width="421" height="115" alt="image" src="https://github.com/user-attachments/assets/5d1a59a8-aa1d-48db-abd0-7b2c400c719d" />

#### Toggle Scenario Management

<img width="419" height="198" alt="image" src="https://github.com/user-attachments/assets/ab04efbf-ecc8-4dd7-ae74-0e31b20cbbe2" />

- **Click the header** "Scenario Management" to expand/collapse
- **Icon**: Tool settings icon
- **Collapsed by default**: Keeps interface clean
- **Expand when**: Creating new scenarios

#### Create Scenario from Current Lights

**Button**: "💾 Create Scenario Current Lights"

Creates a scenario from all lights currently in your scene.

**Steps:**
1. **Set up your lights** in the scene
2. **Adjust** energy, color, position, rotation for each light
3. **Click** "💾 Create Scenario Current Lights"
4. **Enter scenario name** in popup (e.g., "Day", "Night", "Studio")
5. **Confirm** the creation

**What gets saved:**
- All light objects in scene
- Energy values (0 = light not used in scenario)
- Colors
- Positions
- Rotations
- Light settings (shadow, size, etc.)

Example scenario "DayLight"

<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/f2dddd74-5f4a-4d66-9ebf-9fa6ae0afda9" />

#### Create Blank Scenario

Two ways to create blank scenarios:

**Quick Blank (🟨 button)**
- **Fast creation**: Uses default name pattern
- **No popup**: Immediately creates scenario
- **Name pattern**: "Blank_Scenario_01", "Blank_Scenario_02", etc.
- **Use case**: Quick experimentation, placeholder scenarios

**Advanced Blank (💾 button)**
- **Custom naming**: Shows popup to enter name
- **More control**: Choose descriptive name
- **Use case**: Planned lighting setups

**What is a blank scenario:**
- Scenario with **no lights** initially
- Add lights later using "Add Lights" in Main Panel
- All new lights automatically added to active scenario
- Useful for building scenarios from scratch

#### Create Collections from Scenarios

Organize lights by creating collections named after scenarios.

**Quick Create (🚀 button)**
- **Fast creation**: No popup, automatic naming
- **Creates collections** for each scenario
- **Naming pattern**: "Scenario_[Name]" (e.g., "Scenario_Day")
- **Moves lights**: Assigns lights to scenario collections
- **Safe operation**: Doesn't delete existing collections

**Update Collections (🔄 button)**
- **Updates existing** scenario collections
- **Adds missing lights** to collections
- **Removes** lights no longer in scenario
- **Preserves** collection settings (color, etc.)
- **Use case**: After editing scenarios

**When to use:**
- Complex scenes with many lights
- Better outliner organization
- Visual grouping by scenario
- Collection-based hide/show

## Scenario Mode

The core system for working with scenarios.

#### Enter Scenario Mode

**Button**: "Enter Scenario Mode" (📁 icon)

<img width="422" height="47" alt="image" src="https://github.com/user-attachments/assets/0e1c960e-4079-4a6a-a40e-32d151c79aa6" />

Enters the scenario editing environment.

<img width="420" height="304" alt="image" src="https://github.com/user-attachments/assets/394f8641-ab5b-4fb6-a237-7b409e6c3f77" />

**What happens:**
1. **Scenarios Library** becomes available
2. **Hierarchy filters** to active scenario lights
3. **New lights** automatically join active scenario
4. **Scenario indicator** appears in Lights Hierarchy
5. **Mixer and Blend helpers** become available

**When to enter:**
- Switching between lighting setups
- Editing specific scenarios
- Blending or mixing scenarios
- Comparing scenarios

#### Scenarios Library (Collapsible)

**Location**: Available after entering Scenario Mode

Shows all your created scenarios with management controls.

**Header**: Click to expand/collapse
- **Icon**: Folder icon
- **Label**: "Scenarios Library"
- **Chevron**: Shows expansion state

#### Exit Scenario Mode

**Button**: "Exit Scenario Mode" (❌ icon)
- **Color**: Red alert style
- **Location**: Inside collapsed Scenarios Library
- **Action**: Returns to normal view with all lights
- **Also available**: In Lights Hierarchy when in scenario mode

## Auto-Update Scenario

**Toggle**: Available when scenario is active

<img width="421" height="301" alt="image" src="https://github.com/user-attachments/assets/c04f7970-c598-47a6-b21c-b7d84636dfcc" />

Automatically updates the scenario as you make changes.

**How it works:**
- **When ON**: Changes to lights immediately saved to scenario
- **When OFF**: Manual saving required
- **Updates**: Energy, color, position, rotation, settings
- **Recommended**: Keep ON for real-time workflow

**What gets updated:**
- Light energy (including 0 for unused lights)
- Light color
- Position and rotation
- Light type changes
- Light settings (shadows, size, etc.)

## Manual-Update Scenario

**Toggle**: Available when scenario is active

<img width="419" height="302" alt="image" src="https://github.com/user-attachments/assets/a1b8a236-3ddb-4a30-9905-00be823749f5" />

Manualy updates the scenario as you make changes.

**How it works:**
- **Click ⟲ button to update the scenario
- **Updates**: Energy, color, position, rotation, settings
- **Recommended**: When you want to test things before updating scenario 
- **tips**: disable auto update.

**What gets updated:**
- Light energy (including 0 for unused lights)
- Light color
- Position and rotation
- Light type changes
- Light settings (shadows, size, etc.)


## Switching Scenarios

**Interface**: Scrollable list of scenario buttons

Each scenario shows:
- **Scenario name** as button
- **Light count**: Number of lights in scenario
- **Active indicator**: Highlighted if current scenario

**To switch:**
1. **Click scenario button**
2. **Scene instantly updates** to scenario settings
3. **Hierarchy filters** to scenario lights
4. **Active scenario** shown in header

**Switch behavior:**
- **Energy values** change to scenario settings
- **Colors** update to scenario colors
- **Positions** update if stored
- **Unused lights** set to 0 energy (hidden from rendering)
- **Fast**: Instant switching, no delay

## Scenario Operations

**Per-scenario actions** (available for each scenario):

#### Update Scenario
- **Icon**: Refresh/sync icon
- **Action**: Saves current scene state to scenario
- **Use when**: Auto-update is OFF
- **Updates**: All light properties

#### Rename Scenario
- **Icon**: Pencil/edit icon
- **Action**: Opens popup to change scenario name
- **Validation**: Checks for duplicate names
- **Updates**: All references to scenario

#### Duplicate Scenario
- **Icon**: Copy icon
- **Action**: Creates a copy of the scenario
- **Naming**: Adds ".001" suffix automatically
- **Use case**: Variations of existing scenario

#### Delete Scenario
- **Icon**: Trash icon
- **Confirmation**: "Are you sure?" popup
- **Action**: Permanently removes scenario
- **Warning**: Cannot be undone
- **Safe**: Does not delete light objects

## Scenario Blend A to B

**Purpose**: Smooth animated transition between two scenarios

<img width="417" height="271" alt="image" src="https://github.com/user-attachments/assets/8d1bb18d-a268-44d5-91f9-a9bd5bdd20d7" />

Creates keyframed animation from one scenario to another.

#### Accessing Blend A to B

**Button**: "Blend A to B" (collapsible section)
- **Location**: Below Scenario Mixer
- **Icon**: Animation/timeline icon
- **Collapsed by default**

#### Using Blend A to B

1. **Expand** the Blend A to B section
2. **Select Source Scenario (A)**: Starting point
3. **Select Target Scenario (B)**: Ending point
4. **Set Start Frame**: When transition begins
5. **Set End Frame**: When transition completes
6. **Set Duration**: Number of frames for transition
7. **Preview range**: Optional start/end preview
8. **Create Animation**: Generates keyframes

#### Animation Settings

**Start Frame**
- Frame where Scenario A is at 100%
- Default: Current frame

<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/5a4d7368-4b76-4394-9a8a-4c6ba984a674" />

**Mid Frame**
- Frame where Scenario A is at 50%
- Frame where Scenario B is at 50%

<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/fc1586a0-4df6-4959-9c90-5f04fbcddc83" />

**End Frame**
- Frame where Scenario B is at 100%
- Default: Start frame + duration

<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/57cfbdf2-9b12-4b7e-92ff-584ffbdc95cc" />

**Duration**
- Number of frames for the transition
- Longer = slower transition
- Shorter = faster transition
- Default: 50 frames

**Interpolation**
- **Linear**: Constant speed transition
- **Ease In/Out**: Smooth acceleration/deceleration
- **Bezier**: Custom curve control

#### What Gets Animated

- **Light energy**: Smoothly changes from A to B
- **Light colors**: Color transition between scenarios
- **All scenario lights**: Each light animated independently
- **Keyframes**: Added to timeline at start and end frames

#### After Creating Animation

- **Timeline shows keyframes** at start and end
- **Scrub timeline** to preview transition
- **Adjust keyframes** in Graph Editor if needed
- **Render animation** for smooth lighting changes

**Use cases:**
- Day-to-night transitions
- Sunrise/sunset animations
- Dramatic lighting reveals
- Time-lapse effects

## Scenario Mixer

**Purpose**: Combine two scenarios into a new mix

<img width="418" height="254" alt="image" src="https://github.com/user-attachments/assets/f6c349b3-9e92-4fef-9972-6765683d6597" />

The mixer allows you to blend settings from two existing scenarios.

#### Accessing Scenario Mixer

**Button**: "Scenario Mixer" (collapsible section)
- **Location**: Below scenarios library
- **Icon**: Mix/blend icon
- **Collapsed by default**

#### Using the Mixer

1. **Expand** the Scenario Mixer section
2. **Select Scenario A**: Choose first scenario to mix
3. **Select Scenario B**: Choose second scenario to mix
4. **Adjust slider**: 0.0 = pure A, 1.0 = pure B, 0.5 = 50/50 mix
5. **Preview**: Scene updates in real-time as you adjust
6. **Save Mix**: Create new scenario from the current mix

**What gets mixed:**
- **Energy values**: Interpolated between A and B
- **Colors**: Blended between A and B colors
- **Positions**: Interpolated (if different)
- **Combined lights**: Union of lights from both scenarios

**Slider behavior:**
- **0.0**: Pure Scenario A
- **0.25**: 75% A, 25% B
- **0.5**: 50/50 mix
- **0.75**: 25% A, 75% B
- **1.0**: Pure Scenario B

#### Saving a Mix

Click **Button**: "Create Scenario current light"
1. **Adjust slider** to desired mix
2. **Click save button**
3. **Enter new scenario name**
4. **New scenario created** with blended values
5. **Mixer stays active** for more experiments

**Use cases:**
- Sunset (mix Day + Night)
- Transition scenarios
- Subtle variations
- Creative lighting experiments



## Scenario Tagging System

**Internal system** for tracking which lights belong to which scenarios.

#### How Tags Work

- Each light has a **"scenario_tag"** property
- Tag is set automatically when adding lights in Scenario Mode
- Tag is updated when switching scenarios
- Energy = 0 means light not used in that scenario
- Tags are invisible to users (automatic management)

TIPS : You can change / Add / remove lights from scenarios manual in custom properties of a light 

<img width="295" height="127" alt="image" src="https://github.com/user-attachments/assets/4d83e944-5c9d-4840-b01f-c2336384bb35" />

#### Scenario Data Storage

Scenario data is stored in:
- **Scene custom properties**: `scene["lighting_scenario_[name]"]`
- **Per-light properties**: Stored with each light object
- **JSON format**: Structured data for reliability
- **Persistent**: Saved with .blend file

# Scenarios Best Practices

#### Naming Conventions

Good scenario names:
- **Descriptive**: "Day_Exterior", "Night_Interior", "Studio_3Point"
- **Consistent**: Use similar patterns
- **Short**: Easier to read in UI
- **No special characters**: Avoid issues

#### Workflow Tips

1. **Start simple**: Create 2-3 basic scenarios first
2. **Build one scenario at a time**: Enter mode, perfect it, exit
3. **Use auto-update**: Keep it ON for real-time workflow
4. **Name immediately**: Don't use default names
5. **Test switching**: Verify scenarios work before building more
6. **Organize with collections**: Use "Create Collections" for complex scenes
7. **Save often**: Scenarios are saved with .blend file

#### Common Patterns

**Time of Day**
- Morning, Noon, Afternoon, Evening, Night
- Blend between them for smooth transitions

**Studio Lighting**
- Key_Light, Fill_Light, Rim_Light, Background
- Mix them for different moods

**Interior/Exterior**
- Interior_Day, Interior_Night
- Exterior_Day, Exterior_Night

**Mood**
- Dramatic, Soft, Neutral, Harsh
- Mystery, Romance, Action

## Scenario Limitations

- **Maximum scenarios**: No hard limit, but UI scrolls after ~10
- **Light count**: Works with any number of lights
- **Performance**: Switching is instant regardless of scene complexity
- **Undo**: Scenario creation/deletion cannot be undone
- **File size**: Minimal impact on .blend file size

---
