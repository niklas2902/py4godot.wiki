<!-- obsidian --><h1 data-heading="py4godot Developer Guide">py4godot Developer Guide</h1>
<h2 data-heading="Installation &#x26; Setup">Installation &#x26; Setup</h2>
<p>Before writing any Python scripts, you need to install the py4godot plugin into your Godot project. The plugin bridges the Python runtime with the Godot engine.</p>
<ul>
<li><strong>Recommended method:</strong> Download it directly from the Godot Asset Library — this is the easiest and most reliable way to install and keep it updated.<br>
</li>
<li><strong>Plugin repository (alternative):</strong> <a href="https://github.com/niklas2902/py4godot" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/niklas2902/py4godot" data-tooltip-position="top">github.com/niklas2902/py4godot</a><br>
</li>
<li><strong>Godot version:</strong> 4.x<br>
</li>
</ul>
<p>Once installed, place your Python scripts anywhere inside your project's <code>res://</code> directory. They can then be attached to nodes directly in the Godot editor, the same way you would attach a GDScript file.</p>
<hr>
<h2 data-heading="Project Structure">Project Structure</h2>
<p>A typical py4godot project looks like this:</p>
<pre><code>project/
├── scenes/
│   ├── main.tscn
│   ├── player.tscn
│   └── mob.tscn
├── scripts/
│   ├── player.py
│   ├── mob.py
│   └── hud.py
└── project.godot
</code></pre>
<p>Python scripts are attached to nodes via the Godot editor's script panel, just like <code>.gd</code> files. Each script file that defines a node class must use the <code>@gdclass</code> decorator (covered below).</p>
<hr>
<h2 data-heading="Constructing Objects">Constructing Objects</h2>
<p>In <strong>py4godot</strong>, object construction closely follows the mental model of Godot and GDScript. However, due to Python's lack of native function overloading, there are a few important differences—especially when working with core types.</p>
<h3 data-heading="Godot Classes">Godot Classes</h3>
<p>Most engine classes such as <code>Node</code>, <code>Area2D</code>, or <code>RigidBody2D</code> can be instantiated directly using their default constructor:</p>
<pre><code class="language-python">from py4godot.classes.Node import Node

node = Node()
</code></pre>
<p>This is conceptually equivalent to:</p>
<pre><code class="language-gdscript">var node = Node.new()
</code></pre>
<p>In practice, you will often not construct nodes manually, but instead work with nodes already present in a scene or instantiated from <code>.tscn</code> files.</p>
<h3 data-heading="Core Types (Vectors, Colors, etc.)">Core Types (Vectors, Colors, etc.)</h3>
<p>Core types — such as <code>Vector2</code>, <code>Vector3</code>, <code>Color</code>, and similar low-level data structures — behave differently.</p>
<p>Instead of using Python constructors, they must be created using <strong>static factory methods</strong>:</p>
<pre><code class="language-python">from py4godot.classes.core import Vector2

v = Vector2.new3(1, 2)
</code></pre>
<h4 data-heading="Why this exists">Why this exists</h4>
<p>In Godot (C++/GDScript), classes can define multiple constructors with different argument signatures. Python does not support this pattern directly, so py4godot simulates it using a naming convention:</p>
<pre><code>new{N}
</code></pre>
<p>They follow the order of constructors from the Godot Documentation.</p>
<h4 data-heading="Full pattern reference">Full pattern reference</h4>

Arguments | Method name | Example
-- | -- | --
0 | new0 | Vector2.new0()
1 | new1 | Vector2.new1(vector2)
2 | new2 | Vector2.new2(x, y)

# py4godot Developer Guide

## Installation & Setup
Before writing any Python scripts, you need to install the py4godot plugin into your Godot project. The plugin bridges the Python runtime with the Godot engine.

- **Recommended method:** Download it directly from the Godot Asset Library — this is the easiest and most reliable way to install and keep it updated.
    
- **Plugin repository (alternative):** [[github.com/niklas2902/py4godot](https://github.com/niklas2902/py4godot)](https://github.com/niklas2902/py4godot)
    
- **Godot version:** 4.x
    

Once installed, place your Python scripts anywhere inside your project's `res://` directory. They can then be attached to nodes directly in the Godot editor, the same way you would attach a GDScript file.

---

## Project Structure

A typical py4godot project looks like this:

```
project/
├── scenes/
│   ├── main.tscn
│   ├── player.tscn
│   └── mob.tscn
├── scripts/
│   ├── player.py
│   ├── mob.py
│   └── hud.py
└── project.godot
```

Python scripts are attached to nodes via the Godot editor's script panel, just like `.gd` files. Each script file that defines a node class must use the `@gdclass` decorator (covered below).

---

## Constructing Objects

In **py4godot**, object construction closely follows the mental model of Godot and GDScript. However, due to Python's lack of native function overloading, there are a few important differences—especially when working with core types.

### Godot Classes

Most engine classes such as `Node`, `Area2D`, or `RigidBody2D` can be instantiated directly using their default constructor:

```python
from py4godot.classes.Node import Node

node = Node()
```

This is conceptually equivalent to:

```gdscript
var node = Node.new()
```

In practice, you will often not construct nodes manually, but instead work with nodes already present in a scene or instantiated from `.tscn` files.

### Core Types (Vectors, Colors, etc.)

Core types — such as `Vector2`, `Vector3`, `Color`, and similar low-level data structures — behave differently.

Instead of using Python constructors, they must be created using **static factory methods**:

```python
from py4godot.classes.core import Vector2

v = Vector2.new3(1, 2)
```

#### Why this exists

In Godot (C++/GDScript), classes can define multiple constructors with different argument signatures. Python does not support this pattern directly, so py4godot simulates it using a naming convention:

```
new{N}
```
They follow the order of constructors from the Godot Documentation.
#### Full pattern reference

| Arguments | Method name | Example                 |
| --------- | ----------- | ----------------------- |
| 0         | `new0`      | `Vector2.new0()`        |
| 1         | `new1`      | `Vector2.new1(vector2)` |
| 2         | `new2`      | `Vector2.new2(x, y)`    |

> 💡 **Tip:** If you're unsure which constructor to use, inspect the class via `dir()` or `help()`.

---

## The `@gdclass` Decorator

Every Python class that should function as a Godot script must be annotated with `@gdclass`:

```python
from py4godot.classes import gdclass
from py4godot.classes.Area2D import Area2D

@gdclass
class player(Area2D):
    pass
```
Make sure that the class name matches the name of the script or else, the script will not be loaded correctly
### What this does

The decorator is essential — it:

- Registers the class with Godot
- Enables signals
- Allows the class to be attached to nodes
- Integrates lifecycle callbacks

### Without it

Your class will not behave as a valid Godot script, and will likely fail silently. This is one of the most common sources of errors.

---

## Exporting Variables

py4godot uses a dataclass-style syntax for declaring node variables. A plain type annotation makes the variable visible and editable in the Godot Inspector:

```python
@gdclass
class enemy(Node):
    speed: float
    label: str
```

Prefixing the name with an underscore makes it **private** — it will not appear in the Inspector:

```python
@gdclass
class enemy(Node):
    speed: float        # visible in Inspector
    _internal: float    # private, not shown
```

This maps roughly to GDScript's `@export` for public variables and bare `var` for private ones, but using Python's native annotation syntax rather than a decorator.

---

## Lifecycle Methods

py4godot uses the same lifecycle callbacks as Godot. If you're familiar with GDScript, these will behave exactly as expected.

### `_init()` vs `_ready()`

These two methods serve different purposes and are called at different points:

- `_init()` is called when the object is **first created in memory**, before it has entered the scene tree. At this point, child nodes are not yet accessible. Use it to initialize pure Python state — default values, data structures, etc.
- `_ready()` is called when the node **enters the scene tree**, after all children are ready. This is where you should access child nodes, connect signals, and perform setup that depends on the scene hierarchy.

```python
@gdclass
class player(Area2D):

    def _init(self):
        # Safe: initialize Python-side state only
        self.score = 0
        self.alive = True

    def _ready(self):
        # Safe: scene tree is available here
        self.hud = self.get_node("HUD").get_pyscript()
```

A common mistake is calling `get_node()` inside `_init()` — this will fail because the node is not yet in the scene tree.

### Common lifecycle methods

- `_ready()` — called when the node enters the scene tree
- `_process(delta)` — called every frame
- `_physics_process(delta)` — called at fixed physics intervals

```python
def _ready(self):
    self.hide()

def _process(self, delta):
    self.position.x += 100 * delta
```

These methods are automatically called by the engine once your class is registered with `@gdclass`.

---

## Singletons (AutoLoad)

Godot's global singletons (such as `Input`, `ResourceLoader`, etc.) are accessed through a static `instance()` method in py4godot.

```python
from py4godot.classes.Input import Input

input = Input.instance()

if input.is_action_pressed("move_right"):
    ...
```

Use singletons whenever you would normally rely on global engine systems in Godot:

- Input handling
- Scene loading
- Accessing the SceneTree

Avoid instantiating these classes manually — they are managed by the engine.

---

## Signals

Signals are a core part of Godot's architecture and are fully supported in py4godot with a Python-friendly API.

### Defining Signals

Signals are declared as class attributes. The `signal()` call takes a list of `SignalArg` objects describing each argument:

```python
from py4godot import signal
from py4godot.signal_support.SignalArg import SignalArg

@gdclass
class player(Area2D):
    # Signal with no arguments
    hit = signal([])

    # Signal with one argument
    score_changed = signal([SignalArg("new_score", int)])
```

`SignalArg` takes two parameters: the argument name as a string, and its type. The type is used to correctly register the signal with Godot's signal system — it is not used for runtime validation in Python.

### Emitting Signals

```python
self.hit.emit()
self.score_changed.emit(42)
```

### Connecting Signals

```python
self.hit.connect(self._on_hit)
```

### Notes on Signals

- Always define signals as **class-level attributes**, not inside methods
- Signal connections behave the same as in GDScript

---

## Accessing Python Scripts

Unlike GDScript, where methods are directly callable on nodes, py4godot requires an explicit step to access Python-defined behavior on another node.

```python
script = node.get_pyscript()
```

### Example

```python
player = self.get_node("Player").get_pyscript()
player.start(position)
```

### Null safety

Always account for the possibility that no Python script is attached:

```python
script = node.get_pyscript()
if script is not None:
    script.some_method()
```

This replaces Godot's dynamic `call()` usage with a more Pythonic approach.

---

## Constants

Constants defined in Godot classes are exposed directly as class attributes:

```python
from py4godot.classes.core import Vector3

direction = Vector3.UP
```

- Constants should be treated as **read-only**
- They cover directions (`UP`, `DOWN`, `LEFT`, `RIGHT`), zero values (`ZERO`), and common flags
- Enums from Godot classes are also accessible as class attributes in the same way

---

## Properties

Standard Python `@property` decorators work as expected inside `@gdclass` classes and are useful for encapsulating internal state:

```python
@gdclass
class player(Area2D):

    def _init(self):
        self._health = 100

    @property
    def health(self):
        return self._health

    @health.setter
    def health(self, value):
        self._health = max(0, value)
        if self._health == 0:
            self.hit.emit()
```

Note that `@property` is Python-side only — these are not the same as exported variables and will not appear in the Godot Inspector.

---

## Working with Scenes

Scenes are loaded and instantiated using `ResourceLoader`.

```python
from py4godot.classes.ResourceLoader import ResourceLoader

scene = ResourceLoader.instance().load("res://mob.tscn")
instance = scene.instantiate()
```

A common pattern is to preload a scene reference during `_ready()` and instantiate it on demand:

```python
def _ready(self):
    self._mob_scene = ResourceLoader.instance().load("res://mob.tscn")

def create_mob(self):
    return self._mob_scene.instantiate()
```

---

## Working with Nodes

### Accessing child nodes

```python
node = self.get_node("ChildNode")
```

### Calling Python logic on nodes

```python
self.get_node("HUD").get_pyscript().update_score(10)
```

---

## Core Type Usage in Practice

Apart from construction, core types behave exactly like their Godot counterparts:

```python
velocity = Vector2.new3(1, 0) * self.speed

if velocity.length() > 0:
    velocity = velocity.normalized() * self.speed

self.position += velocity * delta
```

---

## SceneTree and Groups

Group operations are identical to GDScript:

```python
self.get_tree().call_group("mobs", "queue_free")
```

---

## Debugging

### Printing to the Godot output panel

Standard `print()` works and its output appears in Godot's Output dock:

```python
print("velocity:", velocity)
```

### Inspecting objects

Use Python's built-in `dir()` and `help()` to explore available methods on any py4godot object at runtime:

```python
print(dir(Vector2))
```

### Debugging with [[debugpy](https://github.com/microsoft/debugpy)](https://github.com/microsoft/debugpy)

Since py4godot runs a real Python interpreter, you can attach a full Python debugger using [[debugpy](https://github.com/microsoft/debugpy)](https://github.com/microsoft/debugpy) — the same debugger used by VS Code's Python extension. This gives you breakpoints, variable inspection, and step-through debugging inside your game scripts.

#### Setup

Install debugpy into the Python environment py4godot is using:

```bash
pip install debugpy
```

#### Starting the debug server

Add the following at the top of your main script or in `_ready()` of your root node:

```python
import debugpy

debugpy.listen(("localhost", 5678))
print("Waiting for debugger to attach...")
debugpy.wait_for_client()  # optional: pauses execution until debugger connects
```

`debugpy.listen()` starts a debug server on the given port. `wait_for_client()` is useful during early startup if you want to step through `_ready()` — remove it if you don't want the game to pause on launch.

#### Attaching from VS Code

In your VS Code workspace, add a launch configuration to `.vscode/launch.json`:

```json
{
    "name": "Attach to py4godot",
    "type": "python",
    "request": "attach",
    "connect": {
        "host": "localhost",
        "port": 5678
    }
}
```

Run your Godot project first, then attach the debugger from VS Code using this configuration. You can now set breakpoints in any `.py` script in your project and they will be hit as the game runs.

#### Notes

- debugpy adds some startup overhead — remove it from your scripts before shipping
- If the port is already in use, change `5678` to any free port and update both places
- `wait_for_client()` will freeze your game until the debugger connects, so use it intentionally

### Common silent failures

Some issues don't raise exceptions but produce no visible output — check for these first:

- Forgetting `@gdclass` — the script is ignored entirely
- Calling `get_node()` in `_init()` instead of `_ready()` — returns `None` silently
- Connecting a signal to a method that doesn't exist — fails at emit time, not connect time

---

## Common Pitfalls

| Mistake                   | Fix                                       |
| ------------------------- | ----------------------------------------- |
| `Vector3()`               | `Vector3.new0()` or `Vector3.new3(x,y,z)` |
| Forgetting `@gdclass`     | Add it above every node class             |
| `node.method()`           | `node.get_pyscript().method()`            |
| `Input()`                 | `Input.instance()`                        |
| `get_node()` in `_init()` | Move to `_ready()`                        |

---

## Minimal Example

```python
from py4godot.classes import gdclass
from py4godot.classes.Node import Node
from py4godot.classes.core import Vector2
from py4godot import signal
from py4godot.signal_support.SignalArg import SignalArg

@gdclass
class example(Node):

    speed: float
    moved = signal([SignalArg("position", Vector3)])

    def _init(self):
        self.speed = 100

    def _ready(self):
        v = Vector2.new3(1, 0)
        print("Direction:", v)

    def _process(self, delta):
        self.position.x += self.speed * delta
        self.moved.emit(self.position)
```

---

## GDScript → py4godot Quick Reference

| GDScript             | py4godot                                          |
| -------------------- | ------------------------------------------------- |
| `Node.new()`         | `Node()`                                          |
| `Input` (global)     | `Input.instance()`                                |
| `signal hit`         | `hit = signal([])`                                |
| `emit_signal("hit")` | `self.hit.emit()`                                 |
| `$Player.method()`   | `self.get_node("Player").get_pyscript().method()` |
| `@export var speed`  | `speed: float`                                    |
| `func _ready()`      | `def _ready(self)`                                |