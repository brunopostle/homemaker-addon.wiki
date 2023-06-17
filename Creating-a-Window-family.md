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



BlenderBIM creates several *Representation Contexts* when you start a new project, but Homemaker uses