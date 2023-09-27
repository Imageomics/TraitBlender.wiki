# The TraitBlender API

---

## Structure of TraitBlender

TraitBlender is designed to streamline the process of 3D model generation and manipulation. Below is an overview of its various components.

### Mesh Generation

Mesh generation is the foundation of TraitBlender. This section describes how TraitBlender generates the 3D meshes for models.

---

### World Background

TraitBlender offers various options for setting the world background in your 3D scene. This section covers those features.

---

### Background

In addition to the world background, TraitBlender provides additional options for background elements. Learn more in this section.

---

### Lights

### Lights

#### SunControls


    Property group for controlling sun related attributes in Blender.

    Attributes:
        strength (FloatProperty): The strength of the sun light.
    

##### Example

```python
# In Progress
```

#### HideSunsOperator


    This operator hides or unhides sun objects in the Blender scene.

    Attributes:
        bl_idname (str): Blender's internal name for this operator.
        bl_label (str): The label for this operator.
        bl_options (set): Options for this operator.
        sun_names (StringProperty): Comma-separated names of sun objects to be hidden or unhidden.
    

##### Example

```python
# In Progress
```

#### ToggleSunsOperator


    This operator toggles the presence of sun objects in the Blender scene.

    Attributes:
        bl_idname (str): Blender's internal name for this operator.
        bl_label (str): The label for this operator.
        bl_options (set): Options for this operator.
        distance (FloatProperty): Distance from the active object to place the suns.
    

##### Example

```python
# In Progress
```

#### UpdateSunStrengthOperator


    This operator updates the strength of sun objects in the Blender scene.

    Attributes:
        bl_idname (str): Blender's internal name for this operator.
        bl_label (str): The label for this operator.
        bl_options (set): Options for this operator.
    

##### Example

```python
# In Progress
```

#### SunControlsPanel


    This panel provides controls for managing sun objects in Blender's UI.

    Attributes:
        bl_label (str): The label for this panel.
        bl_idname (str): Blender's internal name for this panel.
        bl_space_type (str): The space where this panel appears.
        bl_region_type (str): The region where this panel appears.
        bl_category (str): The category where this panel appears.
        bl_context (str): The context in which this panel appears.
        bl_options (set): Options for this panel.
    

##### Example

```python
# In Progress
```

#### execute


        Executes the operator, updating the strength of specified sun objects.

        Parameters:
            context: Blender's context object.

        Returns:
            dict: A dictionary indicating the execution status.
        

##### Example

```python
# In Progress
```

#### draw


        Draws the UI elements for this panel.

        Parameters:
            context: Blender's context object.
        

##### Example

```python
# In Progress
```



Lighting is crucial for bringing out the details in your 3D models. This section explains how TraitBlender handles lighting.

---

### Camera

Camera settings are vital for capturing the right views of your 3D models. This section discusses the camera options available in TraitBlender.

---

### 3D Export

TraitBlender supports multiple formats for exporting your 3D models. This section outlines how to export your projects.

---

### Segmentation / Vertex Groups

This section provides details on how TraitBlender handles segmentation and vertex groups in your 3D models.

---

### Other

This section covers any additional features or settings in TraitBlender not covered in the previous sections.

