# Pico C/C++ SDK
Make sure your pico C/C++ SDK is fully up-to-date, including TinyUSB library.   
If you need to do a fresh install, please refer to [official raspberry pico C/C++ SDK documentation](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)   

# TinyUSB with midi host support
Install and build midi USB host driver for raspberry pico: [usb_midi_host](https://github.com/rppicomidi/usb_midi_host).   
[rppicomidi](https://github.com/rppicomidi) has done a great job in developing USB MIDI host support for raspberry pico, based on TinyUSB.

Refer to [midi USB host driver for raspberry pico](https://github.com/rppicomidi/usb_midi_host) to install the driver.   

# Pico extras (required to support Pimironi's pico audio board)
This demo requires the [pico-extras](https://github.com/raspberrypi/pico-extras) repository to compile.   
You should clone it alongside `pico-sdk`. Assuming you installed pico-sdk in the `$HOME/foo directory`, you should do the following:      

```
cd $HOME/foo
git clone https://github.com/raspberrypi/pico-extras
```   

You will also need to build pico-extras; to do this (assuming pico-SDK is installed and built already, and assuming you installed pico-extras in the `$HOME/foo directory`)   
```
export PICO_SDK_PATH=$HOME/foo/pico-sdk/
cd $HOME/foo/pico-extras
mkdir build
cd build
cmake ..
make
```   

If you're using Visual Studio Code you can add this to `settings.json`:   
```json
{
    "cmake.configureSettings": {"PICO_SDK_POST_LIST_DIRS": "$HOME/foo/pico-extras"}
}
```

# Building picopanion
I assume you have cloned and compiled [usb_midi_host](https://github.com/rppicomidi/usb_midi_host) already, as well as installed pico-extras.   

## Get the project code
(assumes you installed usb_midi_host project in the $HOME/foo directory).   
Clone the picopanion project inside the usb_midi_host directory. (ie. it should be at the same level as the **example** directory).   

```
cd $HOME/foo/usb_midi_host
git clone https://github.com/denybear/picopanion.git
```   
## Command Line Build (skip if you use Visual Studio Code)
Enter this series of commands (assumes you installed the pico-sdk, pico-extras and the usb_midi_host driver in the $HOME/foo directory)   

```
export PICO_SDK_PATH=$HOME/foo/pico-sdk/
cd $HOME/foo/usb_midi_host/picopanion
mkdir build
cd build
cmake ..
make
```   
The build should complete with no errors. The build output is in the build directory you created in the steps above.   
Note: For correct build, you may be required to copy `pico_sdk_import.cmake` from the SDK, as well as `pico_extras_import.cmake` from the pico-extras directory, into your project (`$HOME/foo/usb_midi_host/picopanion`) directory.
