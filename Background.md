# Goal
Create an AudioServerPlugIn user-space audio driver for MacOS that shows up as a virtual audio device in Audio Midi Setup and can be set to sound output to route system audio to another application.

# Virtual Audio Devices
There are multiple ways to take control of system audio on MacOS, but the most supported and popular one is by creating a virtual audio device. This is a userspace driver created by Apple to be used in place of the existing kernel extension pattern that older audio drivers such as Soundflower implemented. Blackhole, eqMac, Sonarworks, and more industry standards utilize this method of creating a virtual audio device. From the user's perspective, after installation, a device will be present in Audio Midi Setup. This happens after the ".driver" bundle is placed into the "/Library/Audio/Plug-Ins/HAL/" directory.

<img width="798" alt="Screenshot 2024-07-23 at 3 50 20 PM" src="https://github.com/user-attachments/assets/3001f225-82ac-4b1d-90be-f31fe4d75a4e">

Using the new device as sound output will start routing all system audio to the device. Our goal will be to use the device as input to the plug in host, which will then output the modified audio stream to headphones or speakers.

***

Most of the industry implementations for virtual audio devices are based on the existing audio driver skeleton the Apple provides to developers - [NullAudio](https://developer.apple.com/documentation/coreaudio/creating_an_audio_server_driver_plug-in), written in C. [Blackhole](https://github.com/ExistentialAudio/BlackHole) is written in C, [Proxy Audio Device](https://github.com/briankendall/proxy-audio-device) is written in C++, and [eqMac](https://github.com/bitgapp/eqMac) is written in Swift. eqMac has by far the best user experience for taking control of system audio, and Swift is a modern language that is more readable and flexible than C. Because of that, we will be using Swift to develop the audio driver, and will be referencing eqMac's implementation for ideas and avenues to take in the process of development.


***

# AudioServerPlugIn
Every modern virtual audio device is based on the [AudioServerPlugIn](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface) interface that Apple provides to allow developers to create audio drivers for MacOS. It contains properties and operations such as [CreateDevice](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1584020-createdevice), [GetPropertyData](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1584016-getpropertydata), and [StartIO](https://developer.apple.com/documentation/coreaudio/audioserverplugindriverinterface/1583972-startio). It allows developers to create callback functions that the core audio HAL calls when prompted, and the development system is based on Microsoft's [Component Object Model](https://learn.microsoft.com/en-us/windows/win32/com/component-object-model--com--portal) (COM). 



Most of the industry implementations for virtual audio devices are based on the existing audio driver skeleton the Apple provides to developers - [NullAudio](https://developer.apple.com/documentation/coreaudio/creating_an_audio_server_driver_plug-in), written in C. [Blackhole](https://github.com/ExistentialAudio/BlackHole) is written in C, other drivers are written in C++, and [eqMac](https://github.com/bitgapp/eqMac) is written in Swift.

## Object model

Typical AudioServer Plug-In consists of the following components:

* Factory function, which name is defined in Info.plist, and which should return the function table of the driver.
* Driver, which consists of the audio object tree and the function pointers table with operations on objects.
* Audio object tree, consisting of objects such as plugin, device, stream, etc., organized in a tree with the plugin object in the root.

The Audio Server invokes the factory function to obtain the function pointer table of the driver and then issues operations on driver's audio objects.

Each audio object has the following characteristics:

* it has a numeric identifier, unique within a driver
* it belongs to one of the predefined audio object classes, also identified by numeric identifiers
* it has a list of owned audio objects (e.g. plugin owns devices, device owns streams, etc.)
* it has a set of properties that can be read and written
* in case of some objects, it has some additional operations (e.g. device has I/O operations)

## Sandboxing

AudioServer plugin operates in its own [sandboxed process](https://developer.apple.com/library/archive/qa/qa1811/_index.html) separate from the system daemon.

## Instance Properties of an AudioServerPlugIn

AbortDeviceConfigurationChange - Stops an ongoing device configuration change.

AddDeviceClient - Adds a client to the device, allowing it to interact with the plugin.

AddRef - Increases the reference count for the plugin instance, used for managing the lifecycle.

BeginIOOperation - Starts an I/O operation on the device.

CreateDevice - Creates a new virtual audio device.

DestroyDevice - Destroys an existing virtual audio device.

DoIOOperation - Performs the actual I/O operation.

EndIOOperation - Ends an I/O operation on the device.

GetPropertyData - Retrieves the value of a specified property.

GetPropertyDataSize - Gets the size of the data for a specified property.

GetZeroTimeStamp - Gets the zero timestamp for synchronization purposes.

HasProperty - Checks if the device has the specified property.

Initialize - Initializes the plugin instance.

IsPropertySettable - Checks if a specified property can be set.

PerformDeviceConfigurationChange - Executes a device configuration change.

QueryInterface - Retrieves pointers to the supported interfaces on an object.

Release - Decreases the reference count for the plugin instance.

RemoveDeviceClient - Removes a client from the device.

SetPropertyData - Sets the value of a specified property.

StartIO - Starts I/O operations on the device.

StopIO - Stops I/O operations on the device.

WillDoIOOperation - Indicates whether an I/O operation will be performed.


***

# Audio HAL (Core Audio)
The Audio Hardware Abstraction Layer (HAL) is the layer of the OS X audio system that acts as an intermediary between the I/O Kit drivers controlling audio hardware and the programs and frameworks in user space that are clients of the hardware. More specifically, the Audio HAL is the standardized device interface for the I/O Kit’s Audio family. It is implemented in the Core Audio framework (CoreAudio.framework) and presents both C-language and Java APIs. In the Audio HAL, all audio data is in 32-bit floating point format.

The API of the Audio HAL includes three main abstractions: audio hardware, audio device, and audio stream.

The audio hardware API gives clients access to audio entities that exist in the “global” space, such as the list of current devices and the default device.
The audio device API enables clients to manage and query a specific audio device and the I/O engines that it contains. An audio device in the Audio HAL represents a single I/O cycle, a clock source based on it, and all the buffers that are synchronized to this cycle. The audio device methods permit a client to, among other things, start and stop audio streams, retrieve and translate the time, and get and set properties of the audio device.
The audio stream API enables a client to control and query an audio stream. Each audio device has one or more audio streams, which encapsulate the buffer of memory used for transferring audio data across the user/kernel boundary. They also specify the format of the audio data.
The abstractions of audio device and audio stream loosely correspond to different I/O Kit Audio family objects in the kernel (see [The Audio Family](https://developer.apple.com/library/archive/documentation/DeviceDrivers/Conceptual/WritingAudioDrivers/AudioOnMacOSX/AudioOnMacOSX.html#//apple_ref/doc/uid/TP30000730-BBCECIDI)). For example, the entity referred to as “audio device” in the Audio HAL corresponds to a combination of an [IOAudioDevice](https://developer.apple.com/documentation/kernel/ioaudiodevice) and [IOAudioEngine](https://developer.apple.com/documentation/kernel/ioaudioengine) in the kernel. For each [IOAudioEngine](https://developer.apple.com/documentation/kernel/ioaudioengine) the Audio HAL finds in the kernel, it generates an audio-device identifier. However, there is considerable overlap of role among the various Audio family and Audio HAL objects and entities.

A critical part of the APIs for audio hardware, devices, and streams involves audio properties and their associated notifications. These APIs allow clients to get and set properties of audio hardware. The “get” methods are synchronous, but the “set” methods work in an asynchronous manner that makes use of notifications. Clients of the Audio HAL implement “listener procs”—callback functions for properties associated with audio hardware, audio devices, or audio streams. When an audio driver changes a property of the hardware, either as a result of user manipulation of a physical control or in response to a “set” method, it sends notifications to interested Audio HAL clients. This results in the appropriate “listener procs” being called.

Just as important as the property APIs is the callback prototype ([AudioDeviceIOProc](https://developer.apple.com/documentation/coreaudio/audiodeviceioproc)) that the audio-device subset of the Audio HAL API defines for I/O management. Clients of the Audio HAL must implement a function or method conforming to this prototype to perform I/O transactions for a given device. Through this function, the Audio HAL presents all inputs and outputs simultaneously in an I/O cycle to the client for processing. In this function, a client of the Audio HAL must send audio data to the audio device (for output), or copy and process the audio data received from the audio device (for input).


***

# Development
eqMac has by far the best user experience for taking control of system audio, and Swift is a modern language that is more readable and flexible than C. Because of that, our end goal will be to use Swift to develop the audio driver, and will be referencing eqMac's implementation for ideas and avenues to take in the process of development. eqMac consulted with Max Heim, developer of [Pancake](https://github.com/0bmxa/Pancake), to develop the driver in Swift. However, eqMac went private while the driver was buggy. From their README -

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/f24200ef-aea1-4a9b-8282-0a0a0edc308e">

NullAudio is the most supported and least buggy audio device, so initially we will be developing one in C and trying to get eqMac to work at the same time, trying to spend around 70% developing one in C and 30% trying to get the older buggy version of eqMac to work. 




