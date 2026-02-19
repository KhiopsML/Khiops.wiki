Khiops with its graphical user interface is not available on macOS. 
You can still launch it with docker. To do this, you first need to install:
- brew
- Colima: It is an alternative to Docker Desktop. 
```bash
# Install Colima and the Docker CLI using Homebrew
brew install colima docker
```
- XQuartz: It is an X Windows System. It is mandatory to display the khiops GUI.

The following commands will launch Khiops:
```bash
# Enable X clients to connect from any host (not only localhost)
xhost +
# Start Colima with default settings
colima start
# Run Khiops in a docker container and display graphics windows on the host computer
# The $HOME directory is accessible to Khiops on the /data directory
docker run -ti -e DISPLAY=host.docker.internal:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v $HOME:/local khiopsml/khiops-desktop:11 khiops
# After Docker session is finished, secure access to the host's X server again
xhost -
``