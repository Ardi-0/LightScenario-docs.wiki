## 🔗 Light Linking

**Location**: Seventh panel (below Collections & Colors)

**Requires**: Blender 4.3+ and Cycles or EEVEE Next render engine

Control which objects are affected by specific lights. Create selective lighting for artistic control.

## Requirements

**Blender version**: 4.3.0 or higher
**Render engine**: Cycles or EEVEE Next

**Panel visibility:**
- **Hidden** if Blender < 4.3
- **Hidden** if using Workbench or other engines
- **Visible** when requirements met

## Light Linking Overview

<img width="418" height="162" alt="image" src="https://github.com/user-attachments/assets/8fedf5a3-8ae3-440a-b2a6-09de9ad89b5f" />

Light linking allows you to:
- **Exclude objects** from specific lights
- **Create selective lighting** for hero objects
- **Block light** on specific objects
- **Advanced lighting control** beyond global illumination

**Use cases:**
- Hero lighting (light only main character)
- Background separation (don't light background)
- Shadow control (block shadows on specific objects)
- Artistic lighting (creative, non-realistic setups)

## Collapsible Section

**Header**: "🔗 Light Linking" with linked icon

<img width="416" height="72" alt="image" src="https://github.com/user-attachments/assets/0efb037d-ecf0-4125-b528-bec595db730f" />

**Click to expand/collapse:**
- **Collapsed**: Clean interface
- **Expanded**: Full controls shown
- **Chevron icon**: Shows expansion state

## Selecting a Light

Light linking controls appear when a light is selected.

**Light selection priority:**
1. **Active object**: Currently active light
2. **Selected object**: First selected light
3. **No light**: Show selection message

**Selection message:**
- "Select a light to manage light linking"
- Appears when no light selected

## Light Linking Header

Shows selected light information.

**Display:**
- **Light name**: Name of selected light
- **Light type icon**: Point, Spot, Sun, or Area icon
- **Colored box**: Distinguishes from other UI

## Initialize Light Linking

**Required**: Before first use on a light

**Button**: "Initialize Light Linking" (green/add icon)

<img width="418" height="279" alt="image" src="https://github.com/user-attachments/assets/904918a5-ae2b-4950-b019-51c5313e98f6" />

**What it does:**
1. **Creates receiver collection**: Objects this light affects
2. **Creates blocker collection**: Objects that block this light
3. **Links light**: Connects light to collections
4. **Sets up system**: Prepares for light linking

**Naming convention:**
- Receiver: "[LightName]_Receivers"
- Blocker: "[LightName]_Blockers"

**Info message**: "💡 Control which objects this light affects"

**One-time action**: Only needed once per light

## Light Linking Controls

**Available after initialization**

#### Receiver Collection

**What it is**: Objects that receive light from this light

<img width="422" height="314" alt="image" src="https://github.com/user-attachments/assets/60e9f5e3-76de-4c99-bade-a01fbecef155" />

**Controls:**
- **Collection selector**: Choose or create collection
- **Current collection**: Shows "[LightName]_Receivers"
- **Modify**: Add/remove objects in outliner

**How it works:**
- **Objects in collection**: Receive light
- **Objects NOT in collection**: Don't receive light (by default)
- **Empty collection**: Light affects all objects

#### Blocker Collection

**What it is**: Objects that block light but don't receive it

**Controls:**
- **Collection selector**: Choose or create collection
- **Current collection**: Shows "[LightName]_Blockers"
- **Modify**: Add/remove objects in outliner

**How it works:**
- **Objects in collection**: Block light, cast shadows
- **Not affected**: Don't receive light themselves
- **Shadow casters**: Create shadows on receivers

## Light Linking Workflow

#### Basic Setup: Selective Lighting

**Goal**: Light only the hero character, not background

1. **Select** the key light
2. **Initialize** light linking (if not already done)
3. **Go to Outliner**
4. **Find** "[LightName]_Receivers" collection
5. **Link hero object** to receivers collection:
   - Select hero object
   - Press **M** → Link to Collection
   - Choose receivers collection
6. **Result**: Light only affects hero

#### Advanced Setup: Background Separation

**Goal**: Separate foreground and background lighting

**Foreground lights:**
1. **Create collection**: "Foreground_Objects"
2. **Add hero objects** to collection
3. **Select each foreground light**
4. **Initialize light linking**
5. **Set receiver collection** to "Foreground_Objects"

**Background lights:**
1. **Create collection**: "Background_Objects"
2. **Add background objects** to collection
3. **Select each background light**
4. **Initialize light linking**
5. **Set receiver collection** to "Background_Objects"

**Result**: Complete control of fore/background lighting

#### Shadow Control

**Goal**: Object casts shadow but doesn't receive light

1. **Select light**
2. **Initialize light linking**
3. **Add object to blocker collection**
4. **Remove from receiver collection** (if present)
5. **Result**: Object blocks light, creates shadow, but stays dark

## Light Linking Modes

#### Mode 1: Inclusive (Whitelist)

**Setup**: Add specific objects to receiver collection

**Behavior**: Only objects in collection receive light

**Use case**: Hero lighting, selective illumination

**Example**:
- Receiver: [Hero, Prop1, Prop2]
- Result: Only hero and props lit, rest of scene dark from this light

#### Mode 2: Exclusive (Blacklist)

**Setup**: Add specific objects to blocker collection

**Behavior**: All objects receive light EXCEPT blockers

**Use case**: Excluding background from light

**Example**:
- Blocker: [Background, Floor]
- Result: Everything lit except background and floor

#### Mode 3: Combined

**Setup**: Use both receiver and blocker collections

**Behavior**: Complex control with inclusions and exclusions

**Use case**: Advanced artistic lighting

**Example**:
- Receiver: [Character, Props]
- Blocker: [Character_Hair]
- Result: Light affects character and props, but not hair

## Collection Management

#### Creating New Collections for Linking

1. **In Outliner**: New Collection button
2. **Name descriptively**: "Hero_Receivers", "Shadow_Blockers"
3. **Add objects**: Link objects to collection
4. **Assign to light**: Select collection in light linking controls

#### Reusing Collections

**Advantages:**
- **Multiple lights**: Use same receiver collection
- **Consistency**: All lights affect same objects
- **Easy updates**: Modify collection, affects all lights

**Example**:
Create "Hero_Group" collection
- Light 1 receivers: "Hero_Group"
- Light 2 receivers: "Hero_Group"
- Light 3 receivers: "Hero_Group"
- Add object to "Hero_Group" → All 3 lights affect it

## Light Linking Tips

#### Performance Considerations

**Light linking has minimal performance impact:**
- Modern render engines optimized
- Collection-based system is efficient
- Use freely for artistic control

**Best practices:**
- **Reuse collections**: Don't create one per light unless needed
- **Organize collections**: Keep structure clean
- **Name clearly**: Know what each collection does

#### Common Patterns

**Studio photography:**
- Key light → Hero only
- Fill light → Hero only
- Rim light → Hero only
- Background light → Background only

**Architectural visualization:**
- Interior lights → Interior objects only
- Exterior lights → Exterior objects only
- Accent lights → Feature objects only

**Character lighting:**
- Face light → Character head only
- Eye light → Character eyes only
- Body light → Character body, props

#### Troubleshooting Light Linking

**Object not receiving light:**
1. **Check receiver collection**: Object must be in collection
2. **Check blocker collection**: Object must NOT be in blocker
3. **Verify light is initialized**: Initialize button should not be visible
4. **Check render engine**: Must be Cycles or EEVEE Next

**Too many shadows:**
1. **Check blocker collections**: Remove unwanted shadow casters
2. **Adjust shadow settings**: On light itself
3. **Use shadow catcher**: For ground planes

**Light affects everything:**
1. **Check collections**: Receiver collection might be empty
2. **Empty = all objects**: Default behavior
3. **Add objects to receiver**: To enable selective lighting

## Light Linking Limitations

**Blender version:**
- **Requires 4.3+**: Feature not available in older versions
- **Check preferences**: Panel auto-hides if not available

**Render engines:**
- **Cycles**: Full support
- **EEVEE Next**: Full support
- **EEVEE (legacy)**: No support
- **Workbench**: No support

**Compatibility:**
- **Collections only**: Cannot link individual objects directly
- **No nested linking**: Collection hierarchy not evaluated
- **One receiver, one blocker per light**: Cannot have multiple

**Workflow:**
- **Cannot undo initialization**: Collections created permanently
- **Manual collection management**: Must use outliner
- **Name changes**: Doesn't auto-update collection names

---
