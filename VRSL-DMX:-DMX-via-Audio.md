DMX via Audio refers to the new feature set released as a standalone add-on to VRSL that allows users to send DMX data through extra surround sound audio channels in a 5.1-enabled stream to control udon sharp scripts across multiple instances. The feature uses a very rudimentary version of amplitude modulation to convert DMX signals into different audio signals that can be detected as simple boolean (On/Off) states. It can either send 8 or 12 bits/booleans of DMX data.

As this addon is standalone, it does *not* need the full installation of VRSL into a unity project for it to work properly. The add-on .unitypackage file alone will suffice. It still will need, however, the VRSL grid node in order to generate the signals from DMX into their appropriate audio signals.

If you want to watch this tutorial in video format, you can watch it [here.](https://youtu.be/dDLCTZjOWro)

# Requirements

Here are the requirements to make DMX via Audio work:

- [The VRSL Grid Node](https://acchosen.gumroad.com/l/xYaPu)

- At least [2 Virtual Audio Cables](https://vb-audio.com/Cable/index.htm?gclid=CjwKCAiAzp6eBhByEiwA_gGq5BXUrT9KX7VV-A5QzUevIEF9VR37dwFvgPhf8PquBNBWJZH0hXJ4choC1hUQAvD_BwE) (We recommend cables A+B).|

- [OBS](https://obsproject.com/)

- Unity 2019.4+

- DMX Software of your choice (We're using QLC+ for this tutorial)

- USharp Video (For the Example Scenes and this tutorial only)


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

Next, we'll look at the center section:

![](https://imgur.com/vt0r4Pb.png)

 - `Enable ArtNet via AM` - This button starts and stops the Audio DMX output. AM stands for "Amplitude Modulation" and Artnet is the DMX network protocol the grid node uses to grab DMX data.

- `Target Audio Channel`  - This is the surround sound channel that the Audio DMX will be output from. By default, it is set to 2 which is the `Center` channel in windows. 0 and 1 are the standard stereo `Left` and `Right` channels so you generally don't want to output it to those channels as that is where standard audio would normally be outputted to. It is possible to use Audio DMX in conjunction with surround sound-up mixers as long as you are willing to sacrifice a channel for it (we recommend the center or subwoofer channel.) We'll be keeping the defaults for this tutorial.

- `AM Target Universe` - This is the DMX universe that the DMX data will be reading from. It will always read the first 12 channels of the selected universe. By default, it tries to read universe 10, as the first 9 universes are also being outputted to the standard pixel grid node. It can read any universe from 1-12. We'll be keeping the defaults for this tutorial.

Once you have everything set up, you can go ahead and hit the `Enable ArtNet via AM ` to enable the system.

## ![](https://imgur.com/rZjQa5d.png)

SideNote: 

![](https://imgur.com/rZjQa5d.png)

- `12-Bit Audio DMX` - This tells what "mode" VRSL Audio DMX is in. There are two modes: 8-bit/Channel mode. and 12-bit/Channel mode. 12 Bit mode is the default mode and allows 12 channels of DMX to be sent through the audio signals. 8 Bit mode is a downscaled version of 12-bit mode and only allows 8 bits of DMX to be sent through. The advantage of 8 Bit mode is that due to there being fewer channels, there is less chance for harmonic interference between the channels which may cause data inaccuracies. It also reduces the load on the pc generating the signals. 12 Bit mode is still default as it is more than stable enough for the majority of scenarios and 8-bit mode should be used only if you don't need as many channels and are extremely concerned about performance. To change the mode in the VRSL Grid node, open the `settings.properties` file (located with the grid node .exe) in notepad and set the `twelveBitMode` property to `false` or `true`, save the changes, and restart the VRSL Grid node.

### Connecting QLC+ To the Grid Node.

This tutorial will assume you have an idea of how Artnet and the grid node work with regards to that, so it will try to quickly just show the steps of getting QLC+ connected and ready to output audio DMX with the grid node.

1. Open QLC+ and add extra universes in the `Input/Output` tab until you hit universe 10.

![](https://imgur.com/KAeAjXb.png)

2. Set Universe 10's Output to `127.0.0.1`. 

![](https://imgur.com/4cxhbAX.png)

3. Go to the Simple Desk tab and set the Universe to 10

![](https://imgur.com/VVUrzwE.png)

From there you can enter using the first 12 channels to control manually toggle the channels (This is good for testing purposes)

## Setting Up With the Unity Editor



