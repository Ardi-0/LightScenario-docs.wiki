## 🌍 World Settings

**Location**: Fourth panel (below Lighting Scenarios)

Manage your world environment and HDRI lighting with enhanced controls including Temperature and Tint adjustments.

## World Selection

Standard Blender world selector in N panel

<img width="418" height="217" alt="World_panel" src="https://github.com/user-attachments/assets/b96911a7-9e02-4dd0-b02a-8ccb846ae436" />

#### Creating a New World

<img width="421" height="59" alt="World_new" src="https://github.com/user-attachments/assets/a1eec931-7137-4cb5-9c64-1fee4aecb3cc" />

1. **Click** the world dropdown (if no world exists)
2. **Select** "New" or use the **+** button
3. **World created** and activated
4. **Default**: Uniform gray background

#### Switching Worlds

- **Dropdown menu**: Shows all worlds in file
- **Click to switch**: Change active world
- **Multiple worlds**: Store different environments

## Use Nodes Toggle

**Property**: "Use Nodes" checkbox

Enables node-based world shading.

**When OFF:**
- Simple color background
- No HDRI support
- Limited controls

**When ON:**
- Full node tree available
- HDRI support enabled
- Advanced shader controls
- Temperature & Tint controls available

**Recommendation**: Keep ON for HDRI workflow

## HDRI Import Section

Enhanced HDRI loading with grid-based selection interface.

#### Select HDRI

**Button**: "Select HDRI" (large, prominent)



Opens a popup window showing all HDRIs in your assets folder as a thumbnail grid.

<img width="343" height="506" alt="World_grid" src="https://github.com/user-attachments/assets/47b99883-fcc8-444e-a88d-04db0bfbc4c5" />

**To use:**
1. **Click** "Select HDRI from Grid" button
2. **Popup window** opens with HDRI thumbnails
3. **Click an HDRI** to load it
4. **Node setup** automatically created
5. **World updates** with HDRI environment

**Grid features:**
- **Thumbnail previews**: Visual selection
- **File names**: Shown under each thumbnail
- **Scrollable**: Handle large HDRI libraries
- **Fast loading**: Optimized preview system
- **Automatic setup**: Creates all required nodes

#### Configuring HDRI Assets Folder

**First time setup** or if path not configured:

1. **Warning box appears**: "⚠️ Configure HDRI assets folder"

<img width="415" height="102" alt="HDRI_no_folder" src="https://github.com/user-attachments/assets/32d46e2c-64ea-4cd6-8a7a-bddccf3c11a2" />

2. **Click** "Open Preferences" button
3. **Preferences panel** opens
4. **Find** "HDRI Assets Folder" setting

<img width="485" height="336" alt="Preferences" src="https://github.com/user-attachments/assets/e0077cee-b8f4-41b3-9194-73f3391ff8aa" />

5. **Click** folder icon to browse
6. **Select** folder containing your HDRIs
7. **Close** preferences
8. **Return** to World Settings panel

**Path validation:**
- **Folder exists**: Grid button is enabled
- **Folder missing**: Error shown with path

<img width="415" height="138" alt="HDRI_incorrect_folder_path" src="https://github.com/user-attachments/assets/12b9759e-dd01-4351-8fc7-7aed1b1d386b" />

- **No path set**: Warning with preferences button

**Supported formats:**
- `.hdr` (Radiance HDR)
- `.exr` (OpenEXR)
- Any format Blender can load as environment texture

## Surface Section

Controls for the world shader, including HDRI-specific controls.


 <img width="419" height="192" alt="HDRI_surface" src="https://github.com/user-attachments/assets/ec3adee7-b1ee-44a1-b3ae-aec95ffc1065" />

#### Environment Texture

**Control**: Image selector for HDRI

**When HDRI is loaded:**
- **Shows**: Current HDRI filename
- **Click**: Opens file browser to change HDRI
- **X button**: Remove HDRI (reverts to background)

**Manual HDRI loading:**
1. **Click** the folder icon
2. **Browse** to HDRI file
3. **Select** and confirm
4. **HDRI loads** (may need manual node setup)

#### Background Color

**Property**: Color picker for background

<img width="424" height="119" alt="World_surface" src="https://github.com/user-attachments/assets/a1557924-a6a3-4537-bcad-da1a878cb496" />

**When to use:**
- **No HDRI**: Set solid background color
- **Mix with HDRI**: Tint the environment
- **Behind transparent**: Shows through alpha

#### Background Strength

**Property**: Slider (0.0 to 10.0+)

Controls the overall brightness of the world.

**Default**: 1.0
- **Lower (0.0 - 1.0)**: Darker environment
- **Higher (1.0+)**: Brighter environment
- **0.0**: Pure black (no lighting from world)

**Typical values:**
- **0.5**: Subtle ambient
- **1.0**: Standard
- **2.0**: Bright outdoor
- **5.0+**: Very bright, strong shadows

## HDRI Adjustment Controls

**Available when**: HDRI_Adjustment node group exists

These controls are automatically created when you load an HDRI through the "Select HDRI from Grid" button.

#### Temperature Control

**Property**: Slider (-1.0 to 1.0)

Adjusts the color temperature of the HDRI.

**Temperature scale:**
- **-1.0**: Maximum warm (orange/red tint)
- **-0.5**: Warm (sunset/candlelight feel)
- **0.0**: Neutral (original HDRI colors)
- **+0.5**: Cool (shade/overcast feel)
- **+1.0**: Maximum cool (blue tint)

TIPS : Value can go up to -5 / 5 for stronger effect.

**How it works:**
- Multiply blend with warm/cool color
- Strength: 0.3 (subtle, realistic)
- Warm color: RGB(1.0, 0.8, 0.6) - orange
- Cool color: RGB(0.6, 0.8, 1.0) - blue

**Use cases:**
- **Sunset scene**: Temperature -0.7 for warm glow
- **Night scene**: Temperature +0.5 for cool moonlight
- **Overcast day**: Temperature +0.3 for subtle cool
- **Golden hour**: Temperature -0.5 to -0.8

#### Tint Control

**Property**: Slider (-1.0 to 1.0)

Adjusts the green-magenta balance of the HDRI.

**Tint scale:**
- **-1.0**: Maximum green tint
- **-0.5**: Subtle green (forest/nature feel)
- **0.0**: Neutral (original HDRI colors)
- **+0.5**: Subtle magenta (warm interior feel)
- **+1.0**: Maximum magenta tint

TIPS : Value can go up to -5 / 5 for stronger effect.

**How it works:**
- Multiply blend with green/magenta color
- Strength: 0.3 (subtle, realistic)
- Green: RGB(0.8, 1.0, 0.8) - subtle green
- Magenta: RGB(1.0, 0.8, 1.0) - subtle magenta

**Use cases:**
- **Correct green cast**: Tint +0.3 to counter green
- **Correct magenta cast**: Tint -0.3 to counter magenta
- **Stylized look**: Extreme values for creative effect
- **Match camera white balance**: Simulate camera WB shifts

## HDRI Rotation

**Property**: Z-axis rotation

**Available when**: Mapping node exists (created with HDRI)

Rotates the HDRI around the scene.

**To adjust:**
1. **Expand** the Mapping node properties (if shown)
2. **Adjust Z rotation**: -180° to +180°
3. **Real-time preview**: Scene updates as you rotate
4. **Find the right angle**: Position sun/light sources

**Use cases:**
- Position sun for desired angle
- Hide/show unwanted elements in HDRI
- Match HDRI lighting to scene composition
- Align HDRI horizon with camera view

## World Settings Workflow

#### Setting Up a New Environment

1. **Enable "Use Nodes"** if not already enabled
2. **Click** "Select HDRI from Grid"
3. **Choose** your HDRI from thumbnail grid
4. **Adjust** Background Strength (typically 0.5-2.0)
5. **Fine-tune** Temperature (-0.5 to +0.5 for subtle)
6. **Correct** Tint if needed (-0.3 to +0.3 typical)
7. **Rotate** HDRI to position lighting (if needed)
8. **Test render** to verify lighting

#### Typical Settings by Scene Type

**Outdoor Day**
- Strength: 1.0 - 1.5
- Temperature: -0.2 to 0.0 (neutral to slightly warm)
- Tint: 0.0 (neutral)

**Outdoor Sunset**
- Strength: 0.8 - 1.2
- Temperature: -0.5 to -0.8 (warm)
- Tint: +0.1 to +0.3 (slight magenta for golden hour)

**Outdoor Night**
- Strength: 0.3 - 0.6
- Temperature: +0.3 to +0.6 (cool)
- Tint: 0.0 to -0.2 (neutral to slight green)

**Indoor Studio**
- Strength: 0.5 - 1.0
- Temperature: 0.0 to -0.3 (neutral to slightly warm)
- Tint: Depends on desired mood

## Temperature & Tint Technical Details

#### Node Structure

When loading HDRI via grid, this node setup is created:

```
[Environment Texture]
    → [HDRI_Adjustment Group]
        → [Background Shader]
            → [World Output]

[Mapping Node] → [Environment Texture]
[Texture Coordinate] → [Mapping Node]
```

#### HDRI_Adjustment Group

Internal node group with:
- **Temperature Mix Node**: Warm/cool color multiplication
- **Tint Mix Node**: Green/magenta color multiplication
- **Blend mode**: MULTIPLY
- **Strength**: 0.3 for subtle, realistic effect

**Why MULTIPLY:**
- Preserves original HDRI detail
- Creates realistic color shifts
- Matches real-world color temperature behavior
- Avoids overexposure

## World Settings Tips

#### Performance

- **Higher resolution HDRIs**: Longer load times, better quality
- **4K recommended**: Good balance of quality and performance
- **8K for finals**: Best quality, slower
- **2K for previews**: Faster workflow

#### Best Practices

1. **Build HDRI library**: Collect various environments
2. **Organize by type**: Exterior, interior, studio
3. **Name descriptively**: "Forest_Morning_8K.hdr"
4. **Test quickly**: Use grid popup for fast comparison
5. **Save presets**: Different worlds for different scenarios
6. **Combine with lights**: HDRI + lights = best results

#### Common Issues

**HDRI too bright:**
- Reduce Background Strength (try 0.5)
- Add lights and reduce HDRI to ambient role

**HDRI too dark:**
- Increase Background Strength (try 2.0-3.0)
- Check HDRI file quality
- Ensure proper exposure in render settings

**Wrong colors:**
- Adjust Temperature first (warm/cool)
- Then adjust Tint (green/magenta)
- Check source HDRI quality

**HDRI not showing:**
- Verify "Use Nodes" is enabled
- Check camera isn't inside geometry
- Verify render engine supports HDRI (Cycles/EEVEE)

---
