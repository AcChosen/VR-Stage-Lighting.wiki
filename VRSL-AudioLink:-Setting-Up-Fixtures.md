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