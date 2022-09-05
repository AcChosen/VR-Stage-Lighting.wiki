This guide will help you set up light fixtures in your VRChat world, and making a Dummy Rig for other light engineers to easily create shows for your venue.

## Adding DMX Fixture Prefabs

### 1. Open the VRSL Control Panel

### 2. Select the prefab to add

### 3. Place the prefab

### 4. Patch the fixtures

**Due to the limitations of universe count in the Gridnode, it is highly recommended to be efficient with how you map your fixtures whenever possible.**
**Using the `Invert Pan` and `Invert Tilt` functionalities to create mirrored setups are one of the best ways to minimize the number of unique fixtures needed.**

## Making a Dummy Rig

If making a Dummy Rig, remember that it only needs the fixtures and fake props made from cubes or other simple geometry in the original world, with similar lighting and post processing so that
the lighting engineers have an idea of how the lighting is set up.
Also ensure that you export your Dummy Rig as a separate scene ina unity package file and can be easily accessible to your venue performers.

Replace your Video Player prefab with the `VRSL-DMX-uDesktopDuplicationReader` prefab from `Assets/VRStageLighting/Prefabs/Other`.
