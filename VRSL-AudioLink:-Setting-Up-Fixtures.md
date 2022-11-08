This is the second part of "AudioLink integration of VRSL" tutorial/wiki series. This page is a continuation of the previous tutorial, [VRSL AudioLink: Initial Setup](https://github.com/AcChosen/VR-Stage-Lighting/wiki/VRSL-AudioLink:-Initial-Setup). Before you begin this page, ensure that you have gone through that tutorial first and been through all the prerequisites for that tutorial as well as many things may not make sense/will be shown without much context unless you have been through the first tutorial. In this section, we will be looking at:

- How to add AudioLink VRSL fixtures to the scene and have them react to AudioLink.
- Going over the different parameters of an AudioLink VRSL Fixture and how to properly set them.
- Going over how the `AudioLinkController-WithVRSLSmoothing` prefab affects the fixtures at runtime.


## Adding AudioLink VRSL Fixtures To The Scene

All of AudioLink Prefabs for VRSL are located in `Assets/VR-Stage-Lighting/Prefabs/AudioLink` and can be dragged in as normal. For this tutorial, however, we will be using the VRSL Control Panel to spawn our fixtures instead as it's a bit easier to access.

To begin, open the VRSL Control Panel as shown here:

![](https://imgur.com/oQy3gMq.png)

And you should have a window like this appear.

![](https://imgur.com/3KIpXyK.png)

We need to get the `Audio Link Prefab Spawn Buttons`. To get there, go inside of the control panel and open the `Show Options`  dropdown button:

![](https://imgur.com/UFZgVEs.png)

The menu should now reveal more buttons and menus as shown:

![](https://imgur.com/RptIRVg.png)
 

Now click the newly appeared `Show AudioLink Prefab Spawn Buttons` dropdown button:

![](https://imgur.com/3eZA6A7.png)

And a bunch more buttons should appear as shown:

![](https://imgur.com/M3xsWYC.png)
-------------------------------------
In the previous tutorial, we used this set of buttons to spawn the standard `AudioLink` prefab object as well as the special `AudioLinkController-WithVRSLSmoothing` prefab.

Right below those buttons, you can see what fixture types are available to us. As more updates get pushed, more fixtures may be added and this menu may be expanded or changed altogether for organizational reasons. So do keep that in mind for readers from the future!

For now, we will be spawning a couple of spotlights to play with in our example.
Go ahead and spawn the first spotlight by clicking the `SpotLight` button. This should spawn a spotlight audiolink prefab at the origin of the world like so:

![](https://imgur.com/cwpP1TM.png)

Assuming your project is set up properly, as demonstrated in the previous tutorials, a spotlight should appear and look like so:

![](https://imgur.com/OS0Hinx.png)


When we spawn the spotlight, the spotlight prefab itself will already be selected. With the gizmo in the scene, we can move the spotlight to our desired location. We will go ahead and move the spotlight near our video player for the sake of convenience. 

![](https://imgur.com/dJT8D00.png)

![](https://imgur.com/VQFHThx.png)


Let's repeat those previous steps and spawn 2 more spotlights and line them up next to our first spotlight like so:

![](https://imgur.com/4yMyqkY.png)

You can also just duplicate or copy/paste the first spotlight we created.

So before start looking at the fixtures, we should take a look at how the VRSL Control Panel is affected by the added VRSL fixtures. If you go ahead and close the options menus by hitting the `Hide Options` dropdown button, you'll notice at the bottom of the control panel there's this massive double-sided list called the `Fixture List`.

![](https://imgur.com/Rze5vPF.png)

![](https://imgur.com/WUtHwOd.png)

This list shows all the DMX and Audiolink fixtures in your scene. Since we are working on an AudioLink scene, we have already disabled the DMX list on the left. If you look on the right side, however, you will see there are 4 dropdown categories. These categories sort the fixtures based on their initial band setting. Initial band setting in this context means the audio band the lights are set to react to before the world is loaded. By default, all AudioLink VRSL fixtures spawn with their band set to `Band 0 (Bass)`.

With that in mind, if we open up the `Band 0 (Bass)` category, we will see our 3 fixtures listed there!

![](https://imgur.com/JYYYzoo.png)

![](https://imgur.com/hvxwrqL.png)


And if we open up the dropdown for one of the fixtures, we can see all the settings for that fixture!

![](https://imgur.com/ON9Jgop.png)

![](https://imgur.com/yxL2ejB.png)

These settings are identical to the ones on the AudioLink VRSL Script that is on the fixture prefab itself. The settings here are copied verbatim for the sake of convenience. We are mentioning this now so you can keep this in the back of your mind when you are working on large projects and want to mass-edit many fixtures at once.

Lets go ahead and close the Control Panel and lets take a look at the fixtures themselves.

## Connecting to Audiolink and AudioLink VRSL Fixture Parameters 

Let's click on our first AudioLInk Fixture prefab and get a quick glance at the settings.

![](https://imgur.com/YWSiKvi.png)

Before we nose dive into that, let's address the elephant in the room: How do we connect the fixtures to AudioLink?
Assuming everything has been set up correctly so far, they should already be connected!
The fixture shaders themselves have access to the global _AudioTexture shader texture property, so if AudioLink is working properly in your world, the fixtures should appropriately react to them. 

To ensure this, go ahead and hit play in the editor window. In the previous tutorial, we set up USharp Video to be able to play videos inside of the editor. So if that part is setup, you'll see the lights immediately start reacting to the music, as shown here:

![](https://imgur.com/2pejjn9.gif)
