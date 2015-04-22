Make sure you have a gcc/clang toolchain, SDL2, CMake and OpenGL-compatible system.

*0. Create a new directory and go to it. For example:

`mkdir /home/$USER/xash3d/ && cd /home/$USER/xash3d/`

*1. Clone a HLSDK repository. We recommend use our fork of HLSDK because this can contain fixes for your architecture.

`git clone https://github.com/SDLash3D/halflife`

*2. Clone this Xash3D repository and go to it. 

`git clone https://github.com/SDLash3D/xash3d && cd xash3d`

*3. Create a directory for a build.

`mkdir build && cd build`

*4. Look to the [[Possible configurations|possible-configurations]] & run CMake.

`cmake ../`

*5. `make`