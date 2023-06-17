A Homemaker add-on style is a sub-folder of the `share/` folder with its name used to assign styles in blender, this style inherits from parent folder(s), so can contain full or partial style information as needed.

This HOWTO follows the creation of a new style containing a Window family and a Wall style. BlenderBIM is changing rapidly, so this workflow may be a bit different in later versions. You can follow this HOWTO by cloning the Homemaker add-on repository and opening the `share/foxhouse/library.ifc` file in BlenderBIM. Each step has been saved as a separate Git revision, so you can replay this HOWTO using the *IFC Git* panel:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/47270dde-972d-4733-8a83-f359961286d6)

## Creating a Style

The style consists of an IFC file containing Types and Materials and some YAML configuration files. Start by creating a folder called `share/foxhouse` and create an empty IFC4 project called `share/foxhouse/library.ifc`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/e8e233b9-5aeb-41fa-acfa-24d9992237ce)

Create or import your Window geometry, note that the convention is to put the origin at the bottom-left-front of the Window opening:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/b5b060b5-24a8-40c3-b8ec-ad7f4384e16d)

Initially this is just a 3D blender object, we need to add it to the IFC project as a *Window Type*; in the *Properties panel* assign an `IfcElementType` of `IfcWindowType`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/dacf8380-5f4f-46fc-81f5-71a4c3fdbd6d)

Give it a name, this will be used as a key later on: `IfcWindowType/MULLION4`

IFC objects can have multiple *Representations*, initially there is just a general `Model\Body\MODEL_VIEW` *Representation*.

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/1bb48637-dbb0-4a5b-aea7-d10b25f499c8)

..BlenderBIM also automatically creates a `Model\Box\MODEL_VIEW` *Representation*, which is just a rectangular bounding-box of our Window, click on the *Switch Representation* button to see this:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/7a53b033-1a34-4d3c-98d8-ad84471d044b)

Switch back to the `Model\Body\MODEL_VIEW` *Representation*, we are going to use this as a basis to create a couple more *Representations* that will be used to cut openings in walls - since our Window opening is not a simple rectangular hole.

BlenderBIM and Homemaker will use a `Model\Profile\ELEVATION_VIEW` *Representation* as an outline to extrude an opening to cut in a wall, add this *IFC Representation* to our `MULLION4` *Window Type*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/73f9cd3f-cc94-4401-87ae-a1d80880b1c3)

Switch to view this representation, this *Profile* is initially a wireframe version of the *Body*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/ebef7dcc-d807-479e-9e55-50642283c68d)

Clean this up to be just the opening shape you want to cut in walls:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/fa19f0fe-5fd5-4db8-b48a-12ae7219524d)

### Create a *Clearance Representation*

The Homemaker add-on will use this *Profile* to generate openings, but for more complex Windows (like ours) you can create a full 3D shape that will be used to cut the opening; this needs to be stored as a `Model\Clearance\MODEL_VIEW` *Representation*. BlenderBIM creates several *Representation Contexts* when you start a new project, but not this *Clearance* context, so you need to create this in the *Scene Properties*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/0b693a27-f26e-4c6b-937e-5b203e90bffc)

Then, similar to the *Profile Representation* above, add a *Clearance Representation* that defines the opening cut for our Window. This is a 3D solid shape rather than a 2D profile:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/228e18b8-47cd-40fa-b54e-4782076a8e94)

### Create a *Material*

Our Window needs to have a *Material*. In *Material Properties*, assign a Blender Material called *Sandstone* to the material, give it a colour. Then create an *IFC Material*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/c4a1bb51-ebc1-4a01-a814-96104570e415)

### Create a *Wall Type*

Now add a *Wall Type*, since this Window is designed to fit a thicker 0.44 metre wall than the Homemaker default outside wall. Start by creating an empty Type:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/6ac94bb0-b2a9-4d91-86e0-262a491b3061)

Then set this as a *Wall Type* with a name `BRICK440`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/57535c2b-9dda-469d-98b8-cac164ae7667)

Wall Types typically don't have a *Representation* like a Window, instead they usually have a *Material Layer Set* that consists of multiple *Material Layers*, each with a set *Thickness* and *Material*. This wall has a single 0.44 metre thick layer with a *Brick* Material (Note that you can't create a Material with an empty Blender Object, so you may have to create a temporary object to add a Material to the scene, then delete this object later):

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/946cc202-2a43-498f-800f-36636c40fcfa)

### Configure Homemaker

Now we need to configure Homemaker to use these *Types*. First create a file called `families.yml`, for now this contains a single *family* called `mullioned window`, with a single *Type* (the `MULLION4` *Window Type* created earlier). Homemaker needs to know the `width` and `height` of the opening, the minimum `side` space between windows and the minimum `end` space to wall corners:

```YAML
---
mullioned window:
  -
    name: MULLION4
    height: 1.985
    width: 2.505
    side: 0.8
    end: 0.6
```

The we need another file called `openings.yml` to tell Homemaker which family to use for each space type:

```YAML
---
kitchen outside window:
  name: mullioned window
  type: window
  cill: 1.05
living outside window:
  name: mullioned window
  type: window
  cill: 0.75
circulation outside window:
  name: mullioned window
  type: window
  cill: 0.75
bedroom outside window:
  name: mullioned window
  type: window
  cill: 0.75
toilet outside window:
  name: mullioned window
  type: window
  cill: 1.05
```

..and finally, a `traces.yml` file to tell Homemaker to use our `BRICK440` *Wall Type* for the `external` condition (the second entry is used to override the `exterior` wall definition in the parent style, otherwise both walls will be drawn):

```YAML
---
BRICK440:
  class: Wall
  ifc: IfcWall
  condition: external
  offset: -0.36
  do_populate_exterior_openings: 1
exterior:
  class: Wall
  ifc: IfcWall
  condition: noop
```

This should now work as a Homemaker style; when modelling the *CellComplex* add a blender material called `foxhouse` to faces that you want to generate with this style.

### Create the rest of the Window family

We actually want a range of Window Types with different widths, so copy the existing Window Type and create some narrower versions:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/ece55a12-30c8-48aa-87f7-96aeb2755393)

Edit the `families.yml` file to add these alternative *Window Types* to the `mullioned window` family:

```YAML
---
mullioned window:
  -
    name: MULLION4
    height: 1.985
    width: 2.505
    side: 0.8
    end: 0.6
  -
    name: MULLION3
    height: 1.985
    width: 1.905
    side: 0.8
    end: 0.6
  -
    name: MULLION2
    height: 1.985
    width: 1.305
    side: 0.8
    end: 0.6
  -
    name: MULLION1
    height: 1.985
    width: 0.705
    side: 0.8
    end: 0.6
```

### Multiple *Materials* for *Type Representations*

Type Representations can use multiple Materials, so here I have added an additional Blender Material slot for a `Timber` material with a blue colour, created an equivalent IFC Material, and assigned it to the Window frames in each of the Window Types in `library.ifc`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/d41d725d-62bf-474c-a9f2-523225ba3c5f)

### Finally

Now you can use this style to model buildings in the Homemaker add-on:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/83935fda-d9c9-4bac-9294-0d402dd5b2d0)

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/06c6d090-0166-448b-b369-8897ec142957)

A future HOWTO will show how to add other *Building Elements* to this style.

Bruno Postle <bruno@postle.net> June 2023