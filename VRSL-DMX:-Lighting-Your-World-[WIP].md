This guide will help you set up light fixtures in your VRChat world, and making a Dummy Rig for other light engineers to easily create shows for your venue.

## Adding DMX Fixture Prefabs

Once you have VRSL installed in your project (see [this page](https://github.com/AcChosen/VR-Stage-Lighting/wiki/Getting-Started:-Setup) on how to do so), you can begin placing the DMX Fixtures using the prefabs provided by the VRSL Control Panel

### 1. Open the Prefabs Menu in the VRSL Control Panel

Open the VRSL Control Panel and expand the `Show Opeions` dropdown.
![image](https://user-images.githubusercontent.com/107726700/188646057-d09d7804-2873-4fbb-ba58-35a64999f00f.png)

Expand the `Show DMX Prefab Spawn Buttons` dropdown.
![image](https://user-images.githubusercontent.com/107726700/188646311-2fdd409f-0cf1-439e-84a3-6c42888c11bc.png)

This menu contains every prefab you'll need to spawn. Lets go over each one.
![image](https://user-images.githubusercontent.com/107726700/188646859-11c8026d-b12e-4f8d-a825-d4d643d2b071.png)

The DMX Reader Screens prefabs are the entry points for the video feed into Unity.
(USharp Video Player) utilizes a video player, and is to go in the uploaded version of the VRChat world.
(Desktop to Editor) utilizes uDesktopDuplication, and is to go in the Dummy Rig of your VRChat world.

### 2. Select your DMX Reader Screen form factor

The DMX Reader Screen must be the first prefab that is placed. This is because there are separate prefabs of each fixture depending on which Reader Screen form factor for optimization reasons. 
### 3. Place the prefab

### 4. Patch the fixtures

**Due to the limitations of universe count in the Gridnode, it is highly recommended to be efficient with how you map your fixtures whenever possible.**
**Using the `Invert Pan` and `Invert Tilt` functionalities to create mirrored setups are one of the best ways to minimize the number of unique fixtures needed.**

## Making a Dummy Rig

If making a Dummy Rig, remember that it only needs the fixtures and fake props made from cubes or other simple geometry in the original world, with similar lighting and post processing so that
the lighting engineers have an idea of how the lighting is set up.
Also ensure that you export your Dummy Rig as a separate scene ina unity package file and can be easily accessible to your venue performers.

Replace your Video Player prefab with the `VRSL-DMX-uDesktopDuplicationReader` prefab from `Assets/VRStageLighting/Prefabs/Other`.
