## ⚡ Batch Operations

**Location**: Fifth panel (below World Settings)

<img width="421" height="391" alt="image" src="https://github.com/user-attachments/assets/8b8e9ad7-725c-4612-8fe8-0d883082c208" />

Perform operations on multiple lights at once. Save time when managing complex lighting setups.

## Visibility Section

Controls for showing/hiding selected lights.

<img width="417" height="88" alt="image" src="https://github.com/user-attachments/assets/7e0e9747-0c88-468c-8543-370abe30c15b" />

**Header**: "👁️ Visibility (X)" - X = number of selected lights

#### Toggle View Button

**Action**: Toggles viewport visibility for selected lights

**Behavior:**
- **All visible**: Clicking hides all selected
- **All hidden**: Clicking shows all selected
- **Mixed state**: Clicking makes all visible

**Icon**: Eye icon (HIDE_OFF)

**Use cases:**
- Hide rim lights to focus on key lights
- Show only lights being worked on
- Temporarily hide distracting lights

#### Toggle Render Button

**Action**: Toggles render visibility for selected lights

**Behavior:**
- **All enabled**: Clicking disables all selected
- **All disabled**: Clicking enables all selected
- **Mixed state**: Clicking enables all

**Icon**: Camera icon (RESTRICT_RENDER_OFF)

**Use cases:**
- Disable lights for test renders
- Enable only hero lights for quick previews
- Toggle light groups for render comparisons

#### Isolate Button

**Action**: Hides ALL other lights, shows only selected

**What happens:**
1. **Hides**: All lights not selected
2. **Shows**: All selected lights
3. **Viewport only**: Doesn't affect render visibility

**Icon**: Light bulb icon

**Use cases:**
- Focus on specific light group
- Test individual light contribution
- Isolate problematic lights for adjustment

**Tip**: Info text reminds you can use eye icons in hierarchy for individual control

## Batch Rename Section

Powerful tools for renaming multiple lights at once.

<img width="417" height="124" alt="image" src="https://github.com/user-attachments/assets/dd732989-1a62-4e5c-a1d4-81bc29cfc9ed" />

**Header**: "🏷️ Batch Rename"

#### When No Lights Selected

Shows information about rename modes:
- **Pattern + Numbers**: Sequential naming
- **Find & Replace**: Search and replace text
- **Add Prefix/Suffix**: Add text to beginning/end
- **Type/Collection Prefix**: Add type or collection name

#### Add Type Button

**Action**: Adds light type prefix to selected light names

<img width="515" height="301" alt="image" src="https://github.com/user-attachments/assets/fd7feb1c-c505-488e-bf7c-38093294028f" />

**Examples:**
- "KeyLight" → "SPOT_KeyLight"
- "FillLight" → "AREA_FillLight"
- "Backlight" → "POINT_Backlight"

**Rename mode**: `TYPE_PREFIX`

**Use cases:**
- Identify light types quickly
- Organize lights by type
- Export with type information

#### Add Collection Button

**Action**: Adds collection name prefix to selected light names

<img width="516" height="304" alt="image" src="https://github.com/user-attachments/assets/25ee2187-c496-4a02-b946-d4c939d6bc23" />

**Examples:**
- Light in "Studio_Lights" → "Studio_Lights_Light"
- Light in "Exterior" → "Exterior_Light"

**Rename mode**: `COLLECTION_PREFIX`

**Use cases:**
- Group lights by collection
- Track collection membership
- Export organization

#### Advanced Rename Button

**Action**: Opens comprehensive rename dialog

<img width="514" height="328" alt="image" src="https://github.com/user-attachments/assets/87dd4e16-f4bb-4780-943b-3f02f05a5294" />

**Button**: "Advanced Rename..." with preferences icon
- **Scale**: Slightly larger (1.1x)
- **Icon**: Settings/preferences gear

**Opens popup with all rename options:**

##### Pattern Rename Mode

Replace entire name with pattern and numbering.

**Settings:**
- **Pattern**: Base name (e.g., "Studio_Light")
- **Start number**: First number to use (default: 1)
- **Padding**: Number of digits (default: 2)

**Example:**
Pattern: "Key_Light"
Start: 1
Padding: 3

Results:
- "Key_Light_001"
- "Key_Light_002"
- "Key_Light_003"

**Use case**: Complete renaming of light group

##### Find & Replace Mode

Search for text and replace it.

**Settings:**
- **Find**: Text to search for
- **Replace**: Text to replace with
- **Case sensitive**: Optional checkbox

**Example:**
Find: "old"
Replace: "new"

"old_keylight" → "new_keylight"

**Use case**: Batch update naming convention

##### Add Prefix Mode

Add text to the beginning of names.

**Setting:**
- **Prefix**: Text to add

**Example:**
Prefix: "Scene1_"

"KeyLight" → "Scene1_KeyLight"

**Use case**: Namespace lights by scene/shot

##### Add Suffix Mode

Add text to the end of names.

**Setting:**
- **Suffix**: Text to add

**Example:**
Suffix: "_v01"

"KeyLight" → "KeyLight_v01"

**Use case**: Versioning or tagging

##### Type Prefix Mode

Same as quick "Add Type" button, but in dialog.

##### Collection Prefix Mode

Same as quick "Add Collection" button, but in dialog.

**Info text**: Shows "💡 X lights ready to rename"

## Auto Organization Section

Automatically organize lights into collections.

<img width="416" height="137" alt="image" src="https://github.com/user-attachments/assets/b8f19695-c549-4cc4-81db-2587687edbed" />

**Header**: "🔧 Auto Organization"

#### When No Lights Exist

Shows: "No lights to organize" info message

#### Organization Methods

Three buttons for different organization strategies:

##### By Type

**Button**: "By Type" with light icon

<img width="421" height="267" alt="image" src="https://github.com/user-attachments/assets/0101b098-7293-4404-89c1-f901875bdc72" />

**What it does:**
1. **Creates collections** for each light type:
   - "POINT_Lights"
   - "SPOT_Lights"
   - "SUN_Lights"
   - "AREA_Lights"
2. **Moves lights** to corresponding collections
3. **Preserves** existing collection colors
4. **Safe**: Doesn't delete collections

**Use case**: Standard organization by light type

##### By Prefix

**Button**: "By Prefix"

<img width="418" height="227" alt="image" src="https://github.com/user-attachments/assets/1f626223-a175-47f7-82ca-8dc3cefaf0f4" />

**What it does:**
1. **Analyzes light names** for text before `_` or space
2. **Creates collections** for each prefix found
3. **Moves lights** to prefix collections

**Examples:**
- "Key_Light_01" → Collection: "Key"
- "Fill Left" → Collection: "Fill"
- "Rim_Back_Right" → Collection: "Rim"

**Use case**: Organize by naming convention

##### By Suffix

**Button**: "By Suffix" with sort-size icon

<img width="421" height="226" alt="image" src="https://github.com/user-attachments/assets/3c9ca6ad-4851-4459-8f0f-52e8a03dcc72" />

**What it does:**
1. **Analyzes light names** for text after last `_` or space
2. **Creates collections** for each suffix found
3. **Moves lights** to suffix collections

**Examples:**
- "Light_Key_01" → Collection: "01"
- "Studio Left" → Collection: "Left"
- "Spot_Main_A" → Collection: "A"

**Use case**: Organize by light groups/sides

#### Organization Info

Helpful information shown below buttons:
- "💡 Organization methods:"
- "• Type: Groups by light type (SPOT, AREA, etc.)"
- "• Prefix: Groups by text before _ or space"
- "• Suffix: Groups by text after _ or space"

### Batch Operations Tips

#### Selection Strategies

**Select all lights:**
1. Press `A` in 3D Viewport (Select All)
2. Invert selection to keep only lights

**Select by type:**
1. Select one light of desired type
2. Shift + G → Type

**Select by collection:**
1. Click collection in hierarchy
2. Hold Shift, click lights

**Select by name pattern:**
1. Use Select → Select Pattern
2. Enter pattern (e.g., "Key*")

#### Efficient Workflows

**Studio setup naming:**
1. Select all studio lights
2. "Add Type" for type prefixes
3. "By Prefix" to organize

**Scene organization:**
1. Name lights with prefixes (e.g., "Hero_", "Bg_")
2. "By Prefix" to auto-organize
3. Color code collections

**Version control:**
1. Select lights for version
2. Advanced Rename → Add Suffix "_v01"
3. Duplicate and iterate

#### Best Practices

1. **Name before organizing**: Clear names = better organization
2. **Use consistent patterns**: Helps auto-organization
3. **Test on few lights first**: Verify rename results
4. **Save before batch operations**: Safety net for mistakes
5. **Combine methods**: Type + Prefix for detailed organization

### Batch Operation Limitations

- **Selection required**: Most operations need selected lights
- **Undo support**: Limited for some batch operations
- **Collection conflicts**: Existing collections preserved
- **Name uniqueness**: Blender enforces unique names with .001 suffix

---
