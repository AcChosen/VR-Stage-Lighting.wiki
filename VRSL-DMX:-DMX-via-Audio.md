DMX via Audio refers to the new feature set released as a standalone add-on to VRSL that allows users to send DMX data through extra surround sound audio channels in a 5.1-enabled stream to control udon sharp scripts across multiple instances. The feature uses a very rudimentary version of amplitude modulation to convert DMX signals into different audio signals that can be detected as simple boolean (On/Off) states. 

As this addon is standalone, it does *not* need the full installation of VRSL into a unity project for it to work properly. The add-on .unitypackage file alone will suffice. It still will need, however, the VRSL grid node in order to generate the signals from DMX into their appropriate audio signals.

If you want to watch this tutorial in video format, you can watch it [here.](https://youtu.be/dDLCTZjOWro)

# Requirements

Here are the requirements to make DMX via Audio work:

- [The VRSL Grid Node](https://acchosen.gumroad.com/l/xYaPu)

- At least [2 Virtual Audio Cables](https://vb-audio.com/Cable/index.htm?gclid=CjwKCAiAzp6eBhByEiwA_gGq5BXUrT9KX7VV-A5QzUevIEF9VR37dwFvgPhf8PquBNBWJZH0hXJ4choC1hUQAvD_BwE) (We recommend cables A+B).|

- [OBS](https://obsproject.com/)

- Unity 2019.4+


# Setting up the Requirements

## Virtual Audio Cables to Surround Sound Mode

After you've installed 2 virtual audio cables, you'll need to set one of them up to support 5.1 surround sound. By default, virtual audio cables only support stereo audio. To do this, first go to the sound settings page in Windows:

![](https://i.imgur.com/gsDg46M.png)

In the `Playback` tab, right-click on the audio cable you wish to use to send data to OBS. For this tutorial, we will use Audio Cable "B". Then, select `Configure Speakers`.

![](https://i.imgur.com/JFuICtB.png)

From there you will enter a wizard with a few options that allow you to choose the number of audio channels you want your audio cable to have. Go ahead and select `5.1 Surround`.

![](https://i.imgur.com/5QbrcbW.png)

Then just hit next through the next few sets of pages (make sure to leave everything "checked" on those pages that allow you to check them) and then hit finish once you hit the final page, hit finish.

![](https://imgur.com/zQCjhGq.png)

Cable "B" is now set up to support surround sound audio.


## Setting Up OBS to Surround Sound Mode

Since Audio DMX sends audio through surround sound channels on the stream, we need to set up OBS to be able to output 5.1 Surround Sound. To do this, open OBS and go to `Settings` then `Audio`:

![](https://imgur.com/kzrBRhp.png)

And under the `Channels` dropdown, set it to `5.1` and make sure your Sample Rate is set to 48 kHz.

![](https://imgur.com/8wV0zjM.png)

You'll also want to set your `Desktop Audio 2` Device to be your designated surround sound virtual Audio Cable. For this tutorial, that will be Cable "B"

![](https://imgur.com/HRRNy5Q.png)

OBS will be prompting you to restart for the changes to take effect, so go ahead and hit `Apply` then `Ok` and then restart OBS.

![](https://imgur.com/JJjJBjm.png)

OBS should now be set up for surround sound streaming!

## Setting Up the VRSL Grid Node

With this update, the Grid Node will have changed quite a bit from the previous one. We'll go over the changes while also setting up Audio DMX to work with the example scene in Unity.

![](https://imgur.com/ZQHsiGx.png)

First, we'll go over the features in the top right corner:

![](https://imgur.com/ITfOL1F.png)

- `Target Audio Device` - This is the surround sound audio device (Virtual Audio Cable) that the audio DMX signals will be traveling through to get to OBS. For this tutorial, we'll be setting this to Cable "B" which we've previously set up to be a surround-sound audio device.

![](https://imgur.com/lMMZJiR.png)

- `Dummy Audio Device` - This is the stereo audio Device (Virtual Audio Cable) that the audio DMX signals will be traveling through to get to the Unity Editor. The audio travels through the left channel, where Unity can pick it up as a microphone device inside the editor. A script is set up in Unity to get these signals. For this tutorial, we'll be setting this to Cable "A", which should still be a stereo audio device by default.

![](https://imgur.com/N8XpQOo.png)

- `Enable Dummy Audio Output` - This toggle simply enables or disables the Dummy Audio Device output. Disabling this can save some processing power if needed, but it is not recommended especially if you wish to use the Unity Editor to see your audio DMX changes in real time. This is enabled by default.



 
