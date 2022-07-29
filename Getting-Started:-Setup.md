# This page is a step-by-step guide on how to set up a fresh Unity Project that is VRSL 2.0 compatible!
### So if you've never used VRSL before or are starting a new project, this is the place to begin!
- Regardless of if you are making an AudioLink or DMX-powered scene, it is imperative you start here!
- There will be some information about migrating a project at the bottom as well!


## Requirements
### First things first, we'll list the requirements that you need to get started so you can go ahead and download all the software/unity package files that you need, links for each will also be provided!
- Unity 2019.4 (https://unity3d.com/get-unity/download/archive)
- VRChat SDK3 for worlds (Udon) (https://hello.vrchat.com/ You can download it under "Downloads" after you login)
- UdonSharp (https://github.com/vrchat-community/UdonSharp)
- USharp Video Player (https://github.com/MerlinVR/USharpVideo)
- PostProcessing Stack V2 (Unity Package Manager)
- uDesktopDuplication 1.8.0 (https://github.com/hecomi/uDesktopDuplication/releases/tag/v1.8.0)
- AudioLink (https://github.com/llealloo/vrc-udon-audio-link) v2.7+ (Full)
- Recommended: Open Broadcast Software (or streaming software of your choice)
- Recommended: VR Stage Lighting Grid Node (For DMX control) (https://acchosen.gumroad.com/l/xYaPu)
- Recommended: At least one extra screen that can support 16:9 resolutions.

# Initial Project Setup
### It is recommended you install these packages in this order to avoid any possible errors that Unity might throw at you!

1. Open Unity Hub and start a fresh Unity 2019.4 3D project. Save it somewhere secure!
   - Ensure that Post Processing Stack V2 is installed in the Unity Package Manager!
   - If you are upgrading from VRSL 1.0, make sure to backup your project and then remove any trace of VRSL 1.0 from your project, both in the files and in the scenes.

2. Install the newest version of VRChat SDK3 into your project. 

3. Install the newest stable release of UdonSharp. 

4. Install the USharp Video Player (You can use other VRChat video players if you wish, you will just have to replace the Usharp Video Player in some of the video player prefabs.)

5. Install the newest stable release of uDestkopDuplication.
6. Install the newest stable release of AudioLink.
7. Finally, install VRSL 2.0!

You should now have everything you need for your VRSL-compatible project!

# Setting A Scene Up
### Setting a scene up to be ready for VRSL 2.0 has some steps involved. However, 2.0 includes the VRSL Control Panel, so we will be using that to be doing most of our scene setup! When you have installed everything correctly, your project should look something like this:

![](https://i.imgur.com/vMhfv4K.png)

### You can check if everything works by looking at some of the example scenes located in `Assets/VR-Stage-Lighting/Example Scenes` ! The Horizontal Desktop Viewer Example Scene should look something like this!:

![](https://i.imgur.com/9FCDjRU.png)

