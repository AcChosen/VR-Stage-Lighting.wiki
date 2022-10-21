# Start

For this series, we'll be using this demonstration scene as the example starting point for VRSL AudioLink. As stated before, most of this information can be found in the [Project Setup Guide](https://github.com/AcChosen/VR-Stage-Lighting/wiki/Getting-Started:-Project-Setup), so do ensure you read that guide first before coming to this one. You can use whatever scene you may wish, but do note that there are 3 important things setup for this scene:
- The `VRSL-LocalUIControlPanel` prefab is present in this scene. As stated in the project setup guide, this is where most of the global settings for VRSL will be located.
- The `Directional Light (For Depth)` prefab is also present in this scene. This adds the depth-texture to the scene, which allows for most of VRSL's effects to work properly.
- A Layer called `PostProcessing` has been added. The default Post Processing prefabs in VRSL look for a layer called PostProcessing and will automatically assign itself to it if it can find it. Once you've done that, ensure that a `Post-process Layer` component is added to your main camera with the layer parameter on it set to your `PostProcessing` Layer.

You can see all of this here in this image:

![](https://i.imgur.com/GZqNxfo.png)

---

# Setting Up the Control Panel

Before we jump into AudioLink, we need to set up the VRSL control panel to be in AudioLink Mode. To do this, open the control panel by hitting this button and the window should appear before you: 

![](https://i.imgur.com/OphbSNk.png)

Next, since we are not using DMX mode in this project we will go ahead and disable it and all of its features. If you intend to use both DMX and AudioLink in your project, go ahead and skip this step, otherwise, hit the purple DMX button, which should turn it red like this:

![](https://i.imgur.com/sD6favs.png)

---

# Using the Control Panel

Now that the Control Panel is ready to go, we'll begin setting up AudioLink by spawning the appropriate prefabs. To do this, click the `Show Options` button on the VRSL Control Panel, which should drop down a few more options like this:
![](https://imgur.com/8VtDLT3.png)


![](https://imgur.com/pJWsdvq.png)

Next, hit the `Show AudioLink Prefab Spawn Buttons`, which will show a list of useful buttons to spawn all the prefabs you may need for your VRSL AudioLink project.


![](https://imgur.com/rnPMPtp.png)

![](https://imgur.com/zEShGxh.png)


Once this menu is open, you'll see a large list of buttons. These buttons spawn both AudioLink and VRSL AudioLink prefabs. This guide assumes you're starting completely from zero, So the first thing we'll do is add the AudioLink prefab itself. You can do that from the control panel directly by hitting the `Spawn Standard AudioLink Prefab` button:

![](https://imgur.com/typ0xLQ.png)

Which will spawn the AudioLink prefab into your world like so:

![](https://imgur.com/6PdsgC2.png)


Afterward, we can go ahead and move to spawn a controller for AudioLink. There are buttons for bot the standard AudioLink Controller that comes with AudioLink and the modified AudioLink Controller specifically for VRSL. For this tutorial, we will be using the modified `AudioLinkController-WithVRSLSmoothing`. To spawn it, click the `Spawn VRSL AudioLink Controller Button:

![](https://imgur.com/8gDdrdx.png)

Once zoomed in on the controller after it spawned, it should look something like this:

![](https://imgur.com/wq1fr0W.png)

Afterwhich, you will want to ensure that the controller is connected to your AudioLink prefab. To do this, open the dropdown button on the `AudioLinkController-WithVRSLSmoothing` prefab in your hierarchy to access its children. 

![](https://imgur.com/GArLPiC.png)

From there click on the `AudioLinkController` object to view its script in the inspector. 

![](https://imgur.com/0jl7aOr.png)

Finally, drag the `AudioLink` prefab from your hierarchy into the "AudioLink" parameter of the `AudioLinkController` script.


![](https://imgur.com/b5PSNsW.png)

---


# Connecting AudioLink to the USharp Video Player

For the rest of this tutorial to make sense, we need a source of audio to feed into AudioLink. 


