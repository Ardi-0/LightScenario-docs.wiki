## Troubleshooting

Common issues and solutions for Light Manager Pro.

### Installation Issues

#### Addon doesn't appear in preferences

**Symptoms:**
- Can't find "Light Manager Pro" in addon list
- Search returns no results

**Solutions:**
1. **Verify .zip file**: Make sure you have the correct addon file
2. **Don't unzip**: Install the .zip directly, don't extract first
3. **Check Blender version**: Requires Blender 4.0 or higher
4. **Restart Blender**: After installation, restart Blender
5. **Check lighting category**: Filter addons by "Lighting" category

#### Addon won't enable

**Symptoms:**
- Checkbox is greyed out
- Error message appears when enabling

**Solutions:**
1. **Check Python errors**: Look at console (Window → Toggle System Console)
2. **Missing dependencies**: Usually auto-handled, but check console
3. **File permissions**: Ensure Blender can write to scripts folder
4. **Corrupted install**: Remove addon, restart Blender, reinstall

#### Addon disappears after restart

**Symptoms:**
- Addon enabled but doesn't appear after Blender restart

**Solutions:**
1. **Save preferences**: Click "Save Preferences" after enabling
2. **Check startup file**: File → Defaults → Load Factory Settings (then reinstall)
3. **Permissions issue**: Check Blender has write access to config folder

### Panel Issues

#### Light Manager tab not visible

**Symptoms:**
- Can't find "Light Manager" tab in sidebar

**Solutions:**
1. **Press N**: Show sidebar if hidden
2. **Scroll tabs**: Tab might be off-screen, scroll sidebar tabs
3. **Check addon is enabled**: Verify in preferences
4. **Wrong editor**: Make sure you're in 3D Viewport, not other editor

#### Panels are empty or greyed out

**Symptoms:**
- Panels show but have no content
- All buttons greyed out

**Solutions:**
1. **Check context**: Some panels require specific context (e.g., light selected)
2. **Create lights first**: Some features require lights in scene
3. **Verify scene setup**: Ensure scene is properly configured
4. **Restart Blender**: Sometimes UI needs refresh

### Lighting Scenarios Issues

#### Scenarios not switching

**Symptoms:**
- Click scenario button but scene doesn't change

**Solutions:**
1. **Check auto-update**: Turn ON auto-update toggle
2. **Verify scenario data**: Open console, check for error messages
3. **Re-save scenario**: Update scenario with current settings
4. **Check light names**: Renamed lights might break scenario links

#### Scenario data lost

**Symptoms:**
- Scenarios disappeared after reopening file
- Empty scenario list

**Solutions:**
1. **Save .blend file**: Scenarios saved with file, must save!
2. **Check file version**: Open in same Blender version
3. **Console errors**: Check console for data errors
4. **Backup file**: Check for .blend1 backup file

#### Lights not filtering in Scenario Mode

**Symptoms:**
- All lights visible when in scenario mode
- Expected filtering not happening

**Solutions:**
1. **Verify scenario tags**: Lights must have scenario tags
2. **Re-enter scenario mode**: Exit and enter again
3. **Update scenario**: Click update button
4. **Check light energy**: Lights with 0 energy hidden

### HDRI Issues

#### HDRI folder not found

**Symptoms:**
- Red error: "📁 Assets folder not found"
- Path shown but invalid

**Solutions:**
1. **Check path**: Open preferences, verify HDRI folder path
2. **Browse again**: Use folder browser to set correct path
3. **Check permissions**: Ensure folder is readable
4. **Use absolute path**: Avoid relative paths, use full path

#### HDRIs not showing in grid

**Symptoms:**
- Grid popup opens but no HDRIs shown
- Empty grid window

**Solutions:**
1. **Verify folder**: Check folder actually contains .hdr or .exr files
2. **Supported formats**: Only .hdr, .exr, and standard image formats
3. **Check file names**: Avoid special characters in filenames
4. **Reload addon**: Disable and re-enable addon
5. **Console errors**: Check console for loading errors

#### HDRI loads but no lighting

**Symptoms:**
- HDRI visible in background but doesn't light scene
- No environmental lighting

**Solutions:**
1. **Render engine**: Must use Cycles or EEVEE Next
2. **World strength**: Check background strength not 0.0
3. **World output connected**: Verify nodes are connected
4. **Scene lighting**: Check light bounces in render settings
5. **Camera clipping**: Ensure camera far clip shows HDRI

#### Temperature/Tint controls missing

**Symptoms:**
- No temperature or tint sliders
- HDRI loaded but controls not available

**Solutions:**
1. **Load via grid**: Use "Select HDRI from Grid" button, not manual loading
2. **HDRI_Adjustment node**: Check node group exists in world nodes
3. **Recreate setup**: Remove HDRI, reload via grid
4. **Manual creation**: Advanced users can recreate node group manually

### Batch Operations Issues

#### Batch rename not working

**Symptoms:**
- Rename dialog appears but names don't change
- Error message

**Solutions:**
1. **Select lights**: Must have lights selected
2. **Valid names**: Check for invalid characters
3. **Duplicate names**: Blender adds .001 for duplicates
4. **Console errors**: Check console for error messages

#### Organization doesn't create collections

**Symptoms:**
- Click organize button but nothing happens
- No collections created

**Solutions:**
1. **Check light names**: Need valid prefixes/suffixes for prefix/suffix modes
2. **Lights exist**: Must have lights in scene
3. **Console check**: Look for error messages
4. **Type organization**: "By Type" should always work

### Light Linking Issues

#### Light Linking panel not visible

**Symptoms:**
- Can't find Light Linking panel

**Solutions:**
1. **Blender version**: Requires Blender 4.3 or higher
2. **Render engine**: Switch to Cycles or EEVEE Next
3. **Check preferences**: Verify Blender version in Help → About

#### Initialize button doesn't work

**Symptoms:**
- Click initialize but nothing happens

**Solutions:**
1. **Select light**: Must have a light selected
2. **Check console**: Look for error messages
3. **Collection conflicts**: Receiver/blocker collections might already exist with same name
4. **Permissions**: Ensure Blender can create collections

#### Light linking not affecting render

**Symptoms:**
- Collections set up but light still affects all objects

**Solutions:**
1. **Render engine**: Must use Cycles or EEVEE Next (not legacy EEVEE)
2. **Check collections**: Verify objects are in receiver collection
3. **Test render**: Viewport might not show effect, render to confirm
4. **Empty collections**: Empty receiver = affects all (default behavior)

### Performance Issues

#### Slow UI / Laggy panels

**Symptoms:**
- Panels slow to open
- Clicking buttons has delay

**Solutions:**
1. **Many lights**: Performance degrades with 100+ lights
2. **Simplify hierarchy**: Collapse collections in hierarchy
3. **Filter lights**: Use name filter to reduce visible lights
4. **Scene complexity**: Overall scene complexity affects UI
5. **Hardware**: Update GPU drivers

#### Scenario switching is slow

**Symptoms:**
- Delay when switching scenarios
- Blender freezes briefly

**Solutions:**
1. **Many lights**: Each light updated individually
2. **Complex scene**: Overall scene complexity affects switching
3. **Auto-update**: Turn OFF auto-update for faster manual workflow
4. **Optimize scenarios**: Remove unused lights from scenarios

### Miscellaneous Issues

#### Minimap window missing

**Symptoms:**
- Created minimap but can't find window

**Solutions:**
1. **Check other screens**: Might be on different monitor
2. **Toggle off and on**: Click toggle button twice
3. **Window closed**: Recreate with "Create Minimap"
4. **Blender windows**: Check Window menu for orphaned windows

#### Icons not showing correctly

**Symptoms:**
- Missing icons or wrong icons displayed

**Solutions:**
1. **Blender version**: Update to latest Blender
2. **Theme issues**: Try different theme (Preferences → Themes)
3. **Restart Blender**: Refresh icon cache
4. **Corrupted installation**: Reinstall addon

#### Changes not saving

**Symptoms:**
- Settings revert after closing Blender
- Scenarios not saved

**Solutions:**
1. **Save .blend file**: Most settings saved with file, not globally
2. **Preferences**: Some settings in addon preferences (must save preferences)
3. **Auto-save**: Enable auto-save in Blender preferences
4. **File location**: Ensure saving to writable location

### Getting More Help

#### Check the Console

**How to open console:**
- **Windows**: Window → Toggle System Console
- **Mac**: Launch Blender from Terminal to see console
- **Linux**: Launch from terminal

**Look for:**
- Red error messages
- Traceback (Python errors)
- Warnings about missing data

#### Report Issues

If you've tried everything and still have issues:

1. **Check documentation**: Re-read relevant sections
2. **Blender version**: Verify you have Blender 4.0+
3. **Addon version**: Check if update available
4. **Report bug**: Contact through purchase platform
   - Include Blender version
   - Include addon version
   - Describe steps to reproduce
   - Include console errors (if any)

#### Community Support

- **Blender Artists forum**: Active community
- **Blendermarket Q&A**: Support section on product page
- **Gumroad comments**: Q&A with other users

### Known Limitations

These are expected behaviors, not bugs:

- **Maximum lights**: UI performance degrades with 200+ lights
- **Scenario count**: No hard limit, but UI scrolls after ~15 scenarios
- **Collection nesting**: Light Linking doesn't evaluate nested collections
- **Undo limitations**: Some batch operations don't support undo
- **HDRI formats**: Limited to formats Blender supports (.hdr, .exr, jpg, png)
- **Blender versions**: Requires 4.0+, some features require 4.3+ (Light Linking)

---

*Documentation for Light Manager Pro v1.0.0*
*© 2025 Ardidraws*
*All rights reserved.*
