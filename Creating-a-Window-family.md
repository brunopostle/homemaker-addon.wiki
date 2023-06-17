A Homemaker add-on style is a sub-folder of the `share/` folder, the sub-folder name is the key used to assign styles in blender. The style inherits from parent folder(s), so can contain full or partial style information as needed.

This HOWTO follows creation of a new style containing a Window family and a wall style. BlenderBIM is changing rapidly, so this workflow may be a bit different in later versions. You can follow this HOWTO by cloning the Homemaker add-on repository and opening the `share/foxhouse/library.ifc` file in BlenderBIM. Each step has been saved as a separate Git revision, so you can replay each step using the IFC Git panel:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/47270dde-972d-4733-8a83-f359961286d6)

The style consists of an IFC file containing Types and Materials and some YAML configuration files, start by creating a folder called `share/foxhouse` and create an empty IFC4 project called `share/foxhouse/library.ifc`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/e8e233b9-5aeb-41fa-acfa-24d9992237ce)

Create or import your Window geometry, note that the convention is to put the origin at the bottom-left-front of the window opening:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/b5b060b5-24a8-40c3-b8ec-ad7f4384e16d)

This is just a blender object, we need to add it to the IFC project as a *Window Type*, in the *Properties panel* assign an `IfcElementType` of `IfcWindowType`:

![image](https://github.com/brunopostle/homemaker-addon/assets/1747315/dacf8380-5f4f-46fc-81f5-71a4c3fdbd6d)

Give it a name, this will be used as a key later on: `IfcWindowType/MULLION4`.