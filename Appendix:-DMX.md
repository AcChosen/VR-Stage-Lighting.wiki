This page provides information and definitions about DMX for users who want to use it for VRSL but are unfamiliar.

#### Note that this will only cover knowledge required *for VRSL use*, is not comprehensive, and at some times may be inaccurate for clarity or simplicity.

## DMX512

DMX512, often shortened to just DMX, "*is a standard for digital communication networks that are commonly used to control lighting and effects.*" ([Wikipedia](https://en.wikipedia.org/wiki/DMX512))

DMX is built on the idea of **Channels**. 

![image](https://user-images.githubusercontent.com/107726700/188683592-85710e3a-2037-473b-bfbd-3497eef23cbe.png)

A channel is basically a slot for an 8-bit value (0 to 255) which lights can treat as data. 

The 512 in DMX512 refers to how a single DMX cable can carry a maximum of 512 channels. This isn't expressly relevant to us, as we don't run any cables in VRSL, but knowing the nomenclature is, and this unit of 512 channels is referred to as a **Universe**.

DMX Light Fixtures occupy a certain amount of channels based on their complexity.

A very simple light can be just one channel. In fact, this is exactly the case for the **Disco Ball**.

![image](https://user-images.githubusercontent.com/107726700/188683729-660495af-06a8-467a-9118-e1d6ff5820a1.png)

This chart is called a **Fixture Definition** and describes how many channels a fixture requires to function, and what value each channel corresponds to.

Here, `Dimmer` basically means brightness, as it refers to the dimmer circuit within lights that's responsible for controlling the brightness. 

We can find fixtures with more channels when we add capability for color. Strobes are cool too so lets add that.

![image](https://user-images.githubusercontent.com/107726700/188683808-fb399f2a-2d97-475f-87c3-baa57bf11417.png)

Here, we have separate control values for the `Red`, `Green`, and `Blue` light. We also have `Strobe` which basically toggles the light between off and its other current settings. Put another way, a light fixture with `Strobe` enabled, but `Dimmer` disabled, will not be on.

![image](https://user-images.githubusercontent.com/107726700/188688399-639d0392-f756-4f6f-89c7-bb36906a07ff.png)
