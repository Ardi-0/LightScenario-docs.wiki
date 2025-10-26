## 🎨 Collections & Colors

**Location**: Sixth panel (below Batch Operations)

Organize lights into collections and use color tags for visual organization.

### Creating Collections

#### New Collection Button

**Button**: "New" with collection icon

**Action**: Creates a new collection with custom name

**Steps:**
1. **Click** "New" button
2. **Popup appears**: Enter collection name
3. **Type** descriptive name (e.g., "Key_Lights")
4. **Confirm** creation
5. **Collection created** and ready to use

**Default location**: Top level in outliner

### Color Presets

Pre-configured collections with color tags for quick creation.

**Header**: "🎨 Color Presets:"

#### Available Preset Collections

Displayed in a 2-column grid:

| Collection Name | Color Tag | Use Case |
|----------------|-----------|----------|
| **Key Lights** | Red | Main/hero lights |
| **Fill Lights** | Orange | Fill/ambient lights |
| **Rim Lights** | Yellow | Rim/back lights |
| **Accent Lights** | Green | Accent/detail lights |
| **Background Lights** | Blue | Background illumination |
| **FX Lights** | Purple | Special effects lights |

#### Creating Preset Collections

**To create:**
1. **Click** a colored preset button
2. **Collection created** instantly with:
   - Descriptive name
   - Color tag applied
   - Ready to add lights

**Auto-hide:**
- Preset buttons **disappear** after creation
- Only uncreat ed presets shown
- Keeps interface clean

**Visual identification:**
- **Icon**: Color-coded collection icon
- **Outliner**: Collection shows with color
- **Hierarchy**: Color-coded in LightScenario

### Existing Collections Section

Shows collections that contain lights.

**Header**: "Existing Collections:"

#### Collection List

**Displays (up to 5 collections):**
- **Collection name**
- **Light count**: Number of lights in collection
- **Color icon**: Current collection color
- **Color button**: Change collection color

**Format**: "[Name] (X)" where X = light count

#### Set Collection Color

**Button**: Color icon (🎨) on each collection row

**Action**: Opens color picker for collection

**Steps:**
1. **Click** color icon for a collection
2. **Color picker appears** with preset options:
   - Red
   - Orange
   - Yellow
   - Green
   - Blue
   - Purple
   - Pink
   - Brown
   - Gray
   - None (remove color)
3. **Select** desired color
4. **Collection updates** immediately

**Visual feedback:**
- Outliner shows color tag
- Hierarchy shows color-coded icon
- Easy identification in viewport

### Collections Workflow

#### Basic Organization

**Method 1: Manual assignment**
1. **Create collection** (or use preset)
2. **Select lights** in viewport
3. **M key** → Link to Collection
4. **Choose** collection from list
5. **Lights linked** to collection

**Method 2: Drag and drop**
1. **Open outliner**
2. **Drag light** from scene collection
3. **Drop** on target collection
4. **Light linked** to collection

**Method 3: Batch Operations**
1. Use "Auto Organization" (see Batch Operations panel)
2. Automatic collection creation and assignment

#### Color Coding Strategy

**By function:**
- Red: Key lights (main subjects)
- Orange: Fill lights (softening shadows)
- Yellow: Rim lights (edge definition)
- Green: Accent lights (details)
- Blue: Background lights (environment)
- Purple: FX lights (special effects)

**By scene:**
- Red: Indoor lights
- Blue: Outdoor lights
- Green: Practical lights
- Yellow: Hero lights

**By scenario:**
- Red: Day scenario lights
- Blue: Night scenario lights
- Green: Studio scenario lights

#### Advanced Organization

**Nested collections:**
1. **Create parent** collection (e.g., "Studio_Lights")
2. **Create children** (e.g., "Key", "Fill", "Rim")
3. **Organize hierarchy** in outliner
4. **Maintain colors** for each subcollection

**Per-scenario collections:**
1. **Use "Create Collections from Scenarios"** in Scenarios panel
2. **Automatic organization** by scenario
3. **Color code** each scenario collection
4. **Easy scenario management**

### Collections Best Practices

#### Naming Conventions

**Good names:**
- **Descriptive**: "Key_Lights", "Background_Spots"
- **Consistent**: Use similar patterns
- **Hierarchical**: "Studio/Key", "Studio/Fill"
- **Scene-based**: "Scene01_Lights", "Scene02_Lights"

**Avoid:**
- Generic names: "Collection.001", "Lights"
- Special characters: Can cause issues
- Very long names: Hard to read in UI

#### Organization Patterns

**Three-point lighting:**
- Create: Key_Lights (red)
- Create: Fill_Lights (orange)
- Create: Rim_Lights (yellow)

**Location-based:**
- Create: Interior_Lights (blue)
- Create: Exterior_Lights (green)
- Create: Practical_Lights (yellow)

**Scenario-based:**
- Use "Create Collections from Scenarios"
- One collection per scenario
- Color code by time of day

#### Collection Management

**Keep collections clean:**
1. **Remove empty collections**: Periodically cleanup
2. **Merge similar collections**: Avoid duplication
3. **Use subcollections**: Don't flatten everything
4. **Consistent colors**: Same function = same color

**Viewport performance:**
1. **Hide collections**: Use outliner eye icon
2. **Disable render**: Camera icon in outliner
3. **Holdout collections**: For masking (advanced)

### Collections Tips

#### Quick Collection Operations

**In Outliner:**
- **M key**: Move to collection
- **Shift + M**: Link to collection
- **Alt + A**: Deselect all in collection
- **H key**: Hide collection (temporarily)

**Collection visibility:**
- **Eye icon**: Viewport visibility
- **Camera icon**: Render visibility
- **Arrow icon**: Expand/collapse
- **Checkbox**: Selectable in viewport

#### Integration with Other Features

**With Batch Operations:**
1. Select collection in outliner
2. All lights in collection selected
3. Use batch rename/operations
4. Affects entire collection

**With Scenarios:**
1. Create scenario collections
2. Color code by scenario
3. Easy visual identification
4. Organize complex scenes

**With Light Linking:**
1. Create receiver/blocker collections
2. Use in light linking setup
3. Group-based light control

### Collections Limitations

- **Maximum recommended**: ~20 collections for UI performance
- **Color tags**: Limited to Blender's preset colors
- **Hierarchy depth**: Keep to 2-3 levels for clarity
- **Name length**: Very long names truncated in UI

---
