# X-Plane 12 XLinSpeak

Plugin to provide text to speech on Linux updated for 12.4.4

Key features:
* **X-Plane 12.00** _minimum_: There is no attempt to make this work on older versions of X-Plane.
* **64-bit only**: X-Plane is now 64-bit only.
* **X-Plane SDK 400** _minimum_: This is base SDK version for 12.00. Vulkan/Metal and OpenGL are supported.
X-Plane 12.4.4 introduced F6 Group 3 Instruction which caused XLinSpeak to stop working.
This has been fixed with a minor change in len64.c to enable F6 hook. Tested on Linux Mint, But feedback is always welcome.
The SDK used for building has also been updated to the latest X-Plane SDK 4.4.0-r2.
Thanks to Sparker & UglyDwarf for initial code.

## Building
cd src

./build-XLinSpeak_lin_OnLinux
