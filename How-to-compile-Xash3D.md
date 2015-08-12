Make sure you have a gcc/clang toolchain, SDL2, CMake and OpenGL-compatible system.

**1. Create a new directory and go to it. For example:**

`mkdir /home/$USER/xash3d/ && cd /home/$USER/xash3d/`

**2. Clone a HLSDK repository. We recommend use our fork of HLSDK because this may contain fixes for your architecture.**

`git clone https://github.com/SDLash3D/halflife`

**3. Clone this Xash3D repository and go to it.**

`git clone https://github.com/SDLash3D/xash3d && cd xash3d`

**4. Create a directory for a build.**

`mkdir build && cd build`

**5. Look to the [[Possible configurations|possible-configurations]] & run CMake.**

`cmake ../`

**6. `make`**

### Build on non-standard systems
If you have problems with cmake on your system, try make with Makefile.linux