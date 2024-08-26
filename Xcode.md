There are a few settings and configurations to be set in Xcode to develop an AudioServerPlugIn. Here they are -

# Info.plist

<img width="1039" alt="image" src="https://github.com/user-attachments/assets/6db18629-c6fa-415f-8e39-a466dd980b12">

Used the AudioServerPlugIn type UUID and generated a UUID for the CabinEQ_Create factory function to connect to the host through the AudioServerPlugIn interface.

# Build Settings

## Installation Directory

<img width="692" alt="image" src="https://github.com/user-attachments/assets/0ab83611-c385-47a7-b260-8704081cd27e">

## Packaging

<img width="569" alt="image" src="https://github.com/user-attachments/assets/68e8ca5a-0adc-44bc-a883-3b13d6e36d6f">

Notice the .driver extension, and the link to the Info.plist file.

## Signing

<img width="552" alt="image" src="https://github.com/user-attachments/assets/edb05dc8-366f-48d8-b6ba-d68e4efa9e7c">

## Sandboxing

<img width="494" alt="image" src="https://github.com/user-attachments/assets/02f51aa4-2dfe-4a5e-8e3c-b1afc2866893">

Very important to allow the phase script to automatically install the driver at /Library/Audio/Plug-Ins/HAL/ when running the project.

# Build Phases

## Sources

<img width="1670" alt="image" src="https://github.com/user-attachments/assets/d172b193-7b15-4055-9991-9fbecab71185">

## Phase Script

<img width="1502" alt="image" src="https://github.com/user-attachments/assets/934c4e74-bae3-4613-93c2-2dca80250dda">

This automatically installs the driver at /Library/Audio/Plug-Ins/HAL/

You need to create an askpass script at ~/askpass.sh that simply echos your local computer password so that the sudo command can be run.

