# Constructing

In py4godot, constructing Godot objects is straightforward and similar to what you're familiar with in Godot. You can create instances of various Godot classes like Vector3 and Node using their default constructors.

```python
my_vector = Vector3()
my_node = Node()
```

However, in Godot, you're probably used to having access to multiple constructors for classes like Vector3, allowing you to initialize objects in different ways. Since Python does not natively support multiple constructors for a single class, py4godot provides an alternative through static methods. These methods follow a naming convention (new{number of parameters}) to simulate the behavior of different constructors.

For example, to create a Vector3 instance with specific x, y, and z values, you would use:

```python
my_vector = Vector3.new3(1, 2, 3)  # Creating a Vector3 with x, y, z components
```

This approach allows you to choose the constructor that fits your needs while working within Python's constraints.
Singletons

In Godot, singletons (often referred to as AutoLoad scripts) are globally accessible and provide essential services or data. In py4godot, you can access these singletons using the get_instance() method. This method ensures that you retrieve the singleton instance correctly.

For instance, to access the Input singleton, you would do the following:

```python
input_instance: Input = Input.get_instance()
```

This gives you access to all the input-related methods and properties, just as you would expect in Godot.

# API Differences

While most of the Godot API is directly accessible in py4godot, there are a few differences. Specifically, certain methods from the Node class, such as get_tree, get_window, and get_viewport, are not directly available. Instead, they are provided in a separate utility module. You can import these methods from py4godot.utils.utils.

Here's how you can do it:

```python

from py4godot.utils.utils import get_window, get_tree, get_viewport

...

tree = get_tree(node)          # Retrieves the SceneTree from a Node
window = get_window(node)      # Retrieves the Window from a Node
viewport = get_viewport(node)  # Retrieves the Viewport from a Node
```

# Accessing python methods

You can access python classes directly by getting the script. In this case, we have a script attached to `node2`. To access its method more easily than calling the method `call`, we can use `get_pyscript()`
```python
class node2(Node3D):
    ...
    def _process(self, delta):
        python_class = any_node.get_pyscript() # Returns the python class, if a script is attached, else None
        python_class.call_any_method() # We can now call the method of the script
```