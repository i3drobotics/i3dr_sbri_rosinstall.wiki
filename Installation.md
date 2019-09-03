[[_TOC_]]

# Full Installation in short

https://github.com/i3drobotics/i3dr_sbri_rosinstall

1. Use wstool to merge i3dr and isi rosinstalls

```
wstool merge -t src https://raw.githubusercontent.com/i3drobotics/i3dr_sbri_rosinstall/master/i3dr_sbri.rosinstall
wstool merge -t src https://raw.githubusercontent.com/i3drobotics/i3dr_sbri_rosinstall/master/i3dr_ur.rosinstall
wstool merge -t src https://raw.githubusercontent.com/i3drobotics/i3dr_sbri_rosinstall/master/isi_sbri.rosinstall
wstool update -t src
```

2. Install pylon software [pylon_camera](/Ubuntu-Software-Installation/I3DR-&-ISI-Installation#pylon_camera)

3. Install dependencies

    sudo apt-get install gstreamer1.0-tools libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev libopenni2-* libopencv-dev libv4l-dev v4l-utils qv4l2 v4l2ucp 
    sudo apt-get install ros-kinetic-serial ros-kinetic-desktop-full ros-kinectic-moveit ros-kinetic-controller-manager ros-kinetic-industrial-core ros-kinetic-rtabmap-ros ros-kinetic-ddynamic-reconfigure

4. Compile ROS workspace with catkin

    catkin_make -DGSTREAMER_VERSION_1_x=On -DENABLE_I3DR_ALG=OFF

# Packages

## pylon_camera

https://github.com/i3drobotics/pylon_camera

**Software**

- [Official from Basler (needs registration)](https://www.baslerweb.com/en/sales-support/downloads/software-downloads/pylon-5-2-0-linux-x86-64-bit)
- [iind_software/stereo/pylon-5.2.0.13457-x86_64.tar.gz](https://iind.visualstudio.com/_git/iind_software?path=%2Fstereo&version=GBmaster#path=%2Fstereo%2Fpylon-5.2.0.13457-x86_64.tar.gz&version=GBmaster)
  - If you clone the whole iind_software repository you will need to reproduce the instructions at the wiki page [GIT LFS](/Ubuntu-Software-Installation#git-lfs) and the steps below:
    ```
    export GIT_LFS_SKIP_SMUDGE=0
    git clone https://iind.visualstudio.com/iind_software/_git/iind_software
    cd ~/iind_software/stereo
    git lfs pull
    ```

**Installation**

Extract compressed file in the same directory

    cd ~/iind_software/stereo
    tar -xzf pylon-*.tar.gz

Install the SDK

    cd pylon-5.2.0.13457-x86_64
    sudo tar -C /opt -xzf pylonSDK*.tar.gz

**Test**

Run viewer with

    /opt/pylon5/bin/PylonViewerApp

## gscam

Instructions at https://github.com/i3drobotics/gscam

    sudo apt-get install gstreamer1.0-tools libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev

Use -DGSTREAMER_VERSION_1_x=On during catkin_make


## i3dr_pcl_tools

    sudo apt install ros-kinetic-serial


## i3dr_stereo_camera

Check Issues below

## i3dr_deimos

You need a few dependencies, including v4l2:

    sudo apt install libv4l-dev v4l-utils qv4l2 v4l2ucp

And some ROS bits which you may not already have:

    sudo apt install ros-kinetic-joint-state-publisher ros-kinetic-stereo-image-proc ros-kinetic-robot-state-publisher ros-kinetic-xacro ros-kinetic-ddynamic-reconfigure

Copy udev rules for usb permission:

```bash
cd path/to/i3dr_deimos/
sudo cp udev/99-uvc.rules /etc/udev/rules.d/
```

# Issues

## Open

## Solved

### Missing files

**Error**

```

/home/wood/iind_ws/src/i3dr/i3dr_stereo_camera/src/split_laser_frames.cpp:18:44: fatal error: i3dr_stereo_camera/ConfigLaser.h: No such file or directory

/home/wood/code/iind_ws/src/i3dr/i3dr_stereo_camera/src/generate_disparity_no_jr.cpp:215:18: error: ‘class i3dr_stereo_camera::i3DR_DisparityConfig’ has no member named ‘P1’
     _p1 = config.P1;
                  ^
/home/wood/code/iind_ws/src/i3dr/i3dr_stereo_camera/src/generate_disparity_no_jr.cpp:216:18: error: ‘class i3dr_stereo_camera::i3DR_DisparityConfig’ has no member named ‘P2’
     _p2 = config.P2;

/home/wood/iind_ws/src/i3dr/i3dr_stereo_camera/src/split_laser_frames.cpp:18:44: fatal error: i3dr_stereo_camera/ConfigLaser.h: No such file or directory
```

**Solution** 

The problem has now been fixed so using an old commit. Update to the latest repository commit. 

### What is different in image_pipeline? 

I3DR: Needed changing a couple of lines to be used with higher resolution cameras


### Missing References to VTK

**Error**

```
** WARNING ** io features related to pcap will be disabled
** WARNING ** io features related to png will be disabled
-- The imported target "vtkRenderingPythonTkWidgets" references the file
   "/usr/lib/x86_64-linux-gnu/libvtkRenderingPythonTkWidgets.so"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-6.2/VTKTargets.cmake"
but not all the files it references.

-- The imported target "vtk" references the file
   "/usr/bin/vtk"
but this file does not exist.  Possible reasons include:
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The file was deleted, renamed, or moved to another location.
* An install or uninstall procedure did not complete successfully.
* The installation package was faulty and contained
   "/usr/lib/cmake/vtk-6.2/VTKTargets.cmake"
but not all the files it references.

CMake Error at /usr/lib/x86_64-linux-gnu/cmake/Qt5Gui/Qt5GuiConfig.cmake:27 (message):
  The imported target "Qt5::Gui" references the file

     "/usr/lib/x86_64-linux-gnu/libEGL.so"

  but this file does not exist.  Possible reasons include:

  * The file was deleted, renamed, or moved to another location.

  * An install or uninstall procedure did not complete successfully.

  * The installation package was faulty and contained

     "/usr/lib/x86_64-linux-gnu/cmake/Qt5Gui/Qt5GuiConfigExtras.cmake"

  but not all the files it references.

Call Stack (most recent call first):
  /usr/lib/x86_64-linux-gnu/cmake/Qt5Gui/Qt5GuiConfigExtras.cmake:50 (_qt5_Gui_check_file_exists)
  /usr/lib/x86_64-linux-gnu/cmake/Qt5Gui/Qt5GuiConfigExtras.cmake:72 (_qt5gui_find_extra_libs)
  /usr/lib/x86_64-linux-gnu/cmake/Qt5Gui/Qt5GuiConfig.cmake:158 (include)
  /usr/lib/x86_64-linux-gnu/cmake/Qt5Widgets/Qt5WidgetsConfig.cmake:99 (find_package)
  /usr/lib/cmake/vtk-6.2/Modules/vtkRenderingQt.cmake:12 (find_package)
  /usr/lib/cmake/vtk-6.2/vtkModuleAPI.cmake:45 (include)
  /usr/lib/cmake/vtk-6.2/vtkModuleAPI.cmake:15 (vtk_module_load)
  /usr/lib/cmake/vtk-6.2/vtkModuleAPI.cmake:132 (_vtk_module_config_recurse)
  /usr/lib/cmake/vtk-6.2/VTKConfig.cmake:80 (vtk_module_config)
  /usr/lib/x86_64-linux-gnu/cmake/pcl/PCLConfig.cmake:328 (find_package)
  /usr/lib/x86_64-linux-gnu/cmake/pcl/PCLConfig.cmake:468 (find_VTK)
  /usr/lib/x86_64-linux-gnu/cmake/pcl/PCLConfig.cmake:651 (find_external_library)
  i3dr/i3dr_pcl_tools/CMakeLists.txt:5 (find_package)


-- Configuring incomplete, errors occurred!
See also "/home/wood/iind_ws/build/CMakeFiles/CMakeOutput.log".
See also "/home/wood/iind_ws/build/CMakeFiles/CMakeError.log".
Invoking "cmake" failed
```

**Solution**

Created missing link for libvtkRenderingPythonTkWidgets.so

    sudo ln -s /usr/lib/python2.7/dist-packages/vtk/libvtkRenderingPythonTkWidgets.x86_64-linux-gnu.so /usr/lib/x86_64-linux-gnu/libvtkRenderingPythonTkWidgets.so

Backup and updated links for libEGL.so and libGL.so

```
sudo mv /usr/lib/x86_64-linux-gnu/libEGL.so /usr/lib/x86_64-linux-gnu/libEGL.so.original
sudo mv /usr/lib/x86_64-linux-gnu/libGL.so /usr/lib/x86_64-linux-gnu/libGL.so.original
sudo ln -s /usr/lib/x86_64-linux-gnu/libGL.so.1.7.0 /usr/lib/x86_64-linux-gnu/libGL.so
sudo ln -s /usr/lib/x86_64-linux-gnu/libEGL.so.1.1.0 /usr/lib/x86_64-linux-gnu/libEGL.so
```

Compile

    catkin_make

**References**

- https://github.com/autowarefoundation/autoware/issues/795
- https://stackoverflow.com/a/37388122


### pylon: Missing PylonIncludes.h

**Error**

fatal error: pylon/PylonIncludes.h: No such file or directory

**Solution**

Build pylon_camera package first

    catkin_make --pkg pylon_camera

### Missing OpenCV 3.4.1
The package that required it no longer need 3.4.1 and can work with kinetics default 3.3.1