# Building a project

Disclaimer: This description is based on the two exemplary applications app/mom and app/train, which are already included in the package and has been tested on a recent Arch Linux install.

## Requirements

In order to build the general framework the following libraries are needed:

* cmake (with ccmake)
* gcc
* OpenCV 3.0.0 (attention! With OpenCV 3.1.0 you will have to do a full install including the libraries as e.g. described at http://tzutalin.blogspot.co.at/2016/01/installing-opencv-310-and-contrib-lib.html)
* Qt5 (`sudo pacman -S qt5base` or `sudo apt install qt5-default` or whatever your package manager is)

## Building - step by step

**1. Check out the repository**

    user@machine:~>git clone git clone https://github.com/s1hofmann/PipeR.git pipeline_framework

This will clone the project into the pipeline_framework folder within your user's home.

**2. Create build folder**

    user@machine:~>mkdir pipeline_build && cd pipeline_build
    
    user@machine:/~/pipeline_build>ccmake ~/pipeline_framework

Now you can configure the build configuration. If you just want to use the default settings, press (c), (c) and (g) to update the cmake cache, configure the build and finally to generate the build files.
In case you encounter problems you can try to disactived the USE_TBB parameter in the configuration.
During configuration you can switch on/off features like the MOM_TEXT pipeline.

**3. Build**

    user@machine:/~/pipeline_build>make

**4. Run**

Once everything has been built you can now run the framework.

    user@machine:/~/pipeline_build>./piper
    ->No application specified. Aborting.

If you see this output everything should be fine.

To run a specific application, just append its name, e.g.

    user@machine:/~/pipeline_build>./piper train

An application should in general match its toggle option in cmake.

## Applications

Details on the two included applications can be found here:

[app/mom](https://github.com/s1hofmann/pipeline_framework/wiki/Users:Applications:mom)

[app/train](https://github.com/s1hofmann/pipeline_framework/wiki/Users:Applications:train)