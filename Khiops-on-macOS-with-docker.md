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
colima start --cpu 4 --memory 8 --disk 2

# Or start Colima with default settings (2 CPUs, 2GiB memory and 100GiB storage)
# colima start

# Run Khiops in a docker container and display graphics windows on the host computer
# The $HOME directory is accessible to Khiops on the /data directory
docker run -ti -e DISPLAY=host.docker.internal:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v $HOME:/local khiopsml/khiops-desktop:11 khiops
# After Docker session is finished, secure access to the host's X server again
xhost -
```
⚠️  There is a problem with the log window; it is completely black; simply resize it to make it normal.

## About colima configuration
Starting Colima without specifying any parameters creates a VM with 2 CPUs, 2 GiB of memory, and 100 GiB of storage. To improve Khiops's performance, you should adjust these values according to your machine's configuration. For example, the command `colima start --cpu 4 --memory 8 --disk 2` will launch a VM with 4 CPUs, 8 GiB of memory, and 2 GiB of storage. This is more convenient for Khiops, as the size of the memory and the number of CPUs significantly impact its performance. Khiops can run in parallel with at least 3 CPUs. Furthermore, there is no need for a large hard drive as Khiops will use the machine's hard drive.


