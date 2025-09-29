# How to Export a Godot Game with `py4godot`

Exporting a Godot game that uses `py4godot` requires some extra steps because of how Godot handles its exported files. By default, Godot packages everything into a `.pck` file, which can cause two main issues:

1. **Library loading issues** – Dependencies like `libpython` or libraries loaded via `dlopen` cannot be found inside the `.pck`.  
2. **Python import issues** – Python’s standard import system cannot access files stored within the `.pck` file.  

To fix this, you need to manually copy certain Python files to the export directory.

---

## Step 1: Install and Activate the Plugin

To simplify the manual copying process, use the **Py4godot Export** plugin.  

1. Open Godot and go to **Project → Project Settings → Plugins**.  
2. Locate **Py4godot Export** in the list.  
3. Activate the plugin.  

![Plugin Activation](https://github.com/user-attachments/assets/b2c20346-3df8-400a-ba3d-2e4811014d21)

---

## Step 2: Export Your Game

With the plugin enabled:

1. Open the **Export** menu in Godot.  
2. Choose your target platform.  
3. Click **Export Project**.  

The plugin will automatically copy the necessary Python files to the export directory alongside the binary.

---

## Step 3: Verify the Export

After exporting, your directory should look something like this:  

![Export Directory](https://github.com/user-attachments/assets/df57f7b9-dba5-4bc4-b825-09a955402e4c)

Make sure the following are present:  

- Your main binary/executable  
- The `py4godot` Python files  
- Any other dependencies like shared libraries (`.dll`, `.so`, `.dylib`)  

---

## Step 4: Test the Exported Game

1. Run the binary from the export directory.  
2. Check the console for any missing library errors.  
3. Ensure that Python scripts execute correctly.
