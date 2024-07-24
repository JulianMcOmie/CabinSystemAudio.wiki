# Background
There are multiple ways to take control of system audio on MacOS, but the most supported and popular one is by creating a virtual audio device. Blackhole, eqMac, Soundsource, and more industry standards utilize this method. From the user's perspective, after installation, a device will be present in Audio Midi Setup. This happens after the ".driver" bundle is placed into the "/Library/Audio/Plug-Ins/HAL/" directory.

<img width="798" alt="Screenshot 2024-07-23 at 3 50 20 PM" src="https://github.com/user-attachments/assets/3001f225-82ac-4b1d-90be-f31fe4d75a4e">

Using the new device as sound output will start routing all system audio to the device. Our goal will be to use the device as input to the plug in host, which will then output the modified audio stream to headphones or speakers.

***

### AudioServerPlugIn
Every modern virtual audio device is based on the [AudioServerPlugIn](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface) interface that Apple provides to allow developers to create audio drivers for MacOS. It contains properties and operations such as [CreateDevice](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1584020-createdevice), [GetPropertyData](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1584016-getpropertydata), and [StartIO](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1583972-startio). It allows developers to create callback functions that the core audio HAL calls when prompted, and the development system is based on Microsoft's [Component Object Model](https://learn.microsoft.com/en-us/windows/win32/com/component-object-model--com--portal) (COM). 



Most of the industry implementations for virtual audio devices are based on the existing audio driver skeleton the Apple provides to developers - [NullAudio](https://developer.apple.com/documentation/coreaudio/creating_an_audio_server_driver_plug-in), written in C. [Blackhole](https://github.com/ExistentialAudio/BlackHole) is written in C, other drivers are written in C++, and [eqMac](https://github.com/bitgapp/eqMac) is written in Swift. eqMac has by far the best user experience for taking control of system audio, and Swift is a modern language that is more readable and flexible than C. Because of that, we will be using Swift to develop the audio driver, and will be referencing eqMac's implementation for ideas and avenues to take in the process of development.


