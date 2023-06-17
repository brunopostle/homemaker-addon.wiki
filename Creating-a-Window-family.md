A Homemaker add-on style is a sub-folder of the `share/` folder, the sub-folder name is the key used to assign styles in blender. The style inherits from parent folder(s), so can contain full or partial style information as needed.

This HOWTO follows creation of a new style containing a Window family and a wall style. BlenderBIM is changing rapidly, so this workflow may be a bit different in later versions. You can follow this HOWTO by cloning the Homemaker add-on repository and opening the `share/foxhouse/library.ifc` file in BlenderBIM. Each step has been saved as a separate Git revision, so you can replay this HOWTO using the IFC Git panel:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/47270dde-972d-4733-8a83-f359961286d6)

The style consists of an IFC file containing Types and Materials and some YAML configuration files, start by creating a folder called `share/foxhouse` and create an empty IFC4 project called `share/foxhouse/library.ifc`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/e8e233b9-5aeb-41fa-acfa-24d9992237ce)

Create or import your Window geometry, note that the convention is to put the origin at the bottom-left-front of the window opening:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/b5b060b5-24a8-40c3-b8ec-ad7f4384e16d)

This is just a blender object, we need to add it to the IFC project as a *Window Type*, in the *Properties panel* assign an `IfcElementType` of `IfcWindowType`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/dacf8380-5f4f-46fc-81f5-71a4c3fdbd6d)

Give it a name, this will be used as a key later on: `IfcWindowType/MULLION4`

IFC objects can have multiple *Representations*, initially there is just a general `Model\Body\MODEL_VIEW` *Representation*.

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/1bb48637-dbb0-4a5b-aea7-d10b25f499c8)

..BlenderBIM also creates a `Model\Box\MODEL_VIEW` *Representation*, which is just a rectangular bounding-box of our Window, click on the *Switch Representation* button to see this:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/7a53b033-1a34-4d3c-98d8-ad84471d044b)

Switch back to the `Model\Body\MODEL_VIEW` *Representation*, we are going to use this as a basis to create a couple more *Representations* that will be used to cut openings in walls since our Window opening is not a simple rectangular hole.

BlenderBIM and Homemaker will use a `Model\Profile\ELEVATION_VIEW` context as an outline to extrude an opening to cut in a wall, add this *Representation Context* to our `MULLION4` *Window Type*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/73f9cd3f-cc94-4401-87ae-a1d80880b1c3)

Switch to this representation, this *Profile* is initially a wireframe version of the *Body*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/ebef7dcc-d807-479e-9e55-50642283c68d)

Clean this up to be just the opening shape you want to cut in walls:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/fa19f0fe-5fd5-4db8-b48a-12ae7219524d)

The Homemaker add-on will use this *Profile* to generate openings, but for more complex Windows (like ours) you can create a full 3D shape that will be used to cut the opening, this needs to be stored as a `Model\Clearance\MODEL_VIEW` *Representation*. BlenderBIM creates several *Representation Contexts* when you start a new project, but not this *Clearance* context, so you need to create this in the *Scene Properties*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/0b693a27-f26e-4c6b-937e-5b203e90bffc)

Then, similar to the *Profile Representation*, add a *Clearance Represenation* that defines the opening cut for our Window:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/228e18b8-47cd-40fa-b54e-4782076a8e94)

Our Window needs to have a *Material*, in the *Material Properties*, assign a Blender Material called *Sandstone* to the material, give it a colour, then create an *IFC Material*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/c4a1bb51-ebc1-4a01-a814-96104570e415)

Now add a *Wall Type*, since this Window is designed for a thicker wall than the Homemaker default outside wall. Start by creating an empty Type:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/6ac94bb0-b2a9-4d91-86e0-262a491b3061)

Then set this as a *Window Type*:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/57535c2b-9dda-469d-98b8-cac164ae7667)

Wall Types typically don't have a *Representation* like a Window, instead they usually have a *Material Layer Set* that consists of multiple *Material Layers*, each with a set *Thickness* and *Material*.