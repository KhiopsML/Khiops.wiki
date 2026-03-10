Khiops with its graphical user interface is not available on macOS. 
You can still launch it with docker. To do this, you first need to install:
- [brew:](https://brew.sh) a package manager for macOS
- [Colima:](https://github.com/abiosoft/colima) an alternative to Docker Desktop. 
- [XQuartz:](https://www.xquartz.org) an X Windows System. It is mandatory to display the khiops GUI.

The following commands will launch Khiops:
```bash
# Enable X clients to connect from any host (not only localhost)
xhost +

# Start Colima with a configuration suitable for Khiops: 4 CPUs, 8GiB memory and 2GiB disk
colima start --cpu 4 --memory 8 --disk 1

# Or start Colima with default settings (2 CPUs, 2GiB memory and 100GiB storage)
# colima start

# Run Khiops in a docker container and display graphics windows on the host computer
# The $HOME directory is accessible to Khiops on the /macos-home directory
# Khiops uses the host's temporary directory as the temporary directory 
docker run -ti \
    -e DISPLAY=host.docker.internal:0 \
    -e KHIOPS_TMP_DIR=/macos-tmp \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v "$TMPDIR":/macos-tmp \ 
    -v $HOME:/macos-home khiopsml/khiops-desktop:11 khiops

# After Docker session is finished, secure access to the host's X server again
xhost -
```
⚠️  There is a problem with the log window; it is completely black; simply resize it to make it normal.

## About colima configuration
Starting Colima without specifying any parameters creates a VM with 2 CPUs, 2 GiB of memory, and 100 GiB of storage. To improve Khiops's performance, you should adjust these values according to your machine's configuration. For example, the command `colima start --cpu 4 --memory 8 --disk 2` will launch a VM with 4 CPUs, 8 GiB of memory, and 2 GiB of storage. This is more convenient for Khiops, as the size of the memory and the number of CPUs significantly impact its performance. Khiops can run in parallel with at least 3 CPUs. Furthermore, there is no need for a large hard drive as Khiops will use the machine's hard drive.

## Launch Khiops with a script

To launch Khiops with one command, you can copy the following lines in a file named "khiops":
```bash
#!/bin/bash

set -e

# Check if Colima is installed
if ! command -v colima &> /dev/null; then
	echo "Error: Colima is not installed. Please install it with: brew install colima"
	exit 1
fi

# Check dependencies
if ! command -v xhost &> /dev/null; then
	echo "Error: XQuartz is not installed. Please install it with: brew install xquartz"
	exit 1
fi

# Start XQuartz if not already running
if ! pgrep -q Xquartz; then
	echo "Error: XQuartz is not running. Please start it manually."
fi

# If not already started, start Colima
if ! colima status &> /dev/null; then
	CPU_NUMBER=$(sysctl -n hw.ncpu)
	echo "Allocating $CPU_NUMBER CPU cores to Khiops."
	MEMORY_SIZE=$(sysctl -n hw.memsize | awk '{printf "%.0f", $1 / 1024 / 1024 / 1024}')
	echo "Allocating $MEMORY_SIZE GB of memory to Khiops."
	echo "Starting Colima..."
	colima start --cpu $CPU_NUMBER --memory $MEMORY_SIZE --disk 1
fi

# Allow all connections to X11
xhost + &> /dev/null

# Run Khiops in Docker using the khiops-desktop image, mounting the home directory and temporary directory, 
# and setting the DISPLAY environment variable to allow GUI applications to connect to the X server on the host machine. 
docker run \
	-e DISPLAY=host.docker.internal:0 \
	-e KHIOPS_TMP_DIR=/macos-tmp \
	-v /tmp/.X11-unix:/tmp/.X11-unix \
	-v "$HOME":/macos-home \
	-v "$TMPDIR":/macos-tmp \
	khiopsml/khiops-desktop:11 bash -c "cd /macos-home && khiops" 

# Revoke access to X11 after Khiops exits
xhost - &> /dev/null
```
Then add execute permission to the file:
```bash
sudo chmod +x khiops
```
You can run Khiops directly by double-clicking on the file.