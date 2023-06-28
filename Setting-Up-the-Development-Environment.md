## System Requirements
- Visual Studio or Visual Studio Code 
  - Note however that any system with a C++ compiler and CMake can build Khiops
- Python & `pip`
- Java 8
- Git
- MPI:
  - MSMPI (Windows)
  - MPICH (Linux and MacOS)

## Quick Setup

### 1) Create and configure a public-private key pair for GitHub
```bash
# Use Git Bash in windows
> ssh-keygen -t ed25519 -C "your@email.com"
```
Copy the contents of the file containing the public key: `~/.ssh/id_ed25519.pub`. Then, in GitHub, click your icon and go to settings. There go to the _SSH and GPG_ section and clic on "New SSH key". Then copy the contents of your public key in the input text.

### 2) Clone the repository
```bash
> git clone git@github.com:KhiopsML/khiops.git
```
### 3) Install pre-commit
```bash
pip install pre-commit
pre-commit install
```

### 4) Compile
#### 4.1) From the command line
#### 4.2) From Visual Studio Code
#### 4.3) From Visual Studio