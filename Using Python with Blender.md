# Using Python with Blender

## Table of Contents
1. [The bpy module](#the-bpy-module)
2. [Using pip](#using-pip)

---

## The bpy module

The `bpy` module is Blender's Python API for scripting and add-on development. With `bpy`, you can automate tasks, create new functionalities, and even build complex 3D scenes programmatically.

Here are some examples of what you can do with `bpy`:

- Create and manipulate mesh objects
- Set up materials and textures
- Control lighting and camera settings
- Automate animation sequences

To get started, you can import the `bpy` module in Blender's Python scripting editor:

\`\`\`python
import bpy
\`\`\`

---

## Using pip

`pip` is a package manager for Python, and you can use it to install additional Python packages that may not come with Blender's built-in Python environment.

To use `pip` with Blender's Python, you'll need to:

1. Find the Python executable used by Blender.
2. Use that executable to run `pip` commands.

Here's an example using a command line on Windows:

\`\`\`bash
"C:\Program Files\Blender Foundation\Blender\python\bin\python.exe" -m pip install package_name
\`\`\`

By using `pip` in this manner, you can extend the functionalities of Blender's Python environment.

