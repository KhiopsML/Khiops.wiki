Khiops with its graphical user interface is not available on macOS. 
You can still launch it with docker. To do this, you first need to install:
- [brew:](https://brew.sh) a package manager for macOS
- [Colima:](https://github.com/abiosoft/colima) an alternative to Docker Desktop. 
- [XQuartz:](https://www.xquartz.org) an X Windows System. It is mandatory to display the khiops GUI.

To launch Khiops, run the following commands in a terminal. For simpler use, copy them to a file named 'khiops'.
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

# If not already started, start Colima with the number of CPU cores and memory size of the host machine, 
# and a disk size of 3 GB (Khiops will not use the container's disk.).
if ! colima status &> /dev/null; then
	CPU_NUMBER=$(sysctl -n hw.ncpu)
	echo "Allocating $CPU_NUMBER CPU cores to Khiops."
	MEMORY_SIZE=$(sysctl -n hw.memsize | awk '{printf "%.0f", $1 / 1024 / 1024 / 1024}')
	echo "Allocating $MEMORY_SIZE GB of memory to Khiops."
	echo "Starting Colima..."
	colima start --cpu $CPU_NUMBER --memory $MEMORY_SIZE --disk 3
fi

# Allow all connections from localhost to X11
xhost +localhost &> /dev/null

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

⚠️  There is a problem with the log window; it is completely black; simply resize it to make it normal.



