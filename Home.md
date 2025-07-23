Welcome to the Khiops development wiki! This wiki is dedicated for the developers documentation. 

For the user documentation go to http://khiops.org.

## Quick build and run

If you can't find the packages for your operating system in the [releases][releases-page], you can build Khiops from scratch. You will need a C++ compiler, CMake, a JDK, and MPI. See this [page][system-requirements] for more information.

1. Clone the Khiops repository and switch to a tag
> [!CAUTION]
> It is safer to switch to a tag that corresponds to the [latest release][latest-release]. This ensures that you are not using an unstable branch.
2. Build Khiops with CMake:
	```bash
	cd khiops
	cmake --fresh -S . -B build -D TESTING=OFF -D BUILD_JARS=ON -D CMAKE_BUILD_TYPE=Release
	cmake --build build/ --parallel 
	```
3. Build the packages with CPack (optional, for Linux only):
	```bash
 	cd build
 	# Use DEB or RPM generator
 	cpack -G DEB 
 	```
[latest-release]:https://github.com/KhiopsML/khiops/releases/latest
[system-requirements]:https://github.com/KhiopsML/khiops/wiki/Setting-Up-the-Development-Environment#system-requirements
[releases-page]:[https://github.com/KhiopsML/khiops/releases]