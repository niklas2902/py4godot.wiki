# Setting up the Python interpreter for py4godot

To enable autocompletion in PyCharm or VS Code, point your IDE at the Python interpreter bundled with py4godot in this project.

## Interpreter path

The interpreter lives inside the project under `addons/py4godot/`. The exact folder name depends on your operating system:

- **Linux:** `addons/py4godot/cpython-3.14.3-linux64/python/bin/python`
- **macOS:** `addons/py4godot/cpython-3.14.3-darwin64/python/bin/python`
- **Windows:** `addons\py4godot\cpython-3.14.3-windows64\python\python.exe`

These paths are relative to the project root. Adjust the version number (`3.14.3`) if your bundled CPython differs.

## Make the interpreter executable (Linux / macOS only)

On Linux and macOS, the bundled Python binary may not have execute permissions after cloning. From the project root, run:

```bash
chmod +x addons/py4godot/cpython-*/python/bin/python
```

Windows users can skip this step.

## PyCharm

1. Go to *File → Settings → Project → Python Interpreter* (on macOS: *PyCharm → Settings*)
2. Click the gear icon → *Add Interpreter → Add Local Interpreter*
3. Select *System Interpreter* and browse to the path above
4. Click *OK* to apply

## VS Code

1. Open the Command Palette (`Ctrl+Shift+P`, or `Cmd+Shift+P` on macOS)
2. Run *Python: Select Interpreter*
3. Choose *Enter interpreter path...* and enter the path above