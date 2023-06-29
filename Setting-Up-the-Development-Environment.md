## System Requirements
- An IDE with support for C++ and CMake
  - [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
  - [Visual Studio Code](https://code.visualstudio.com/)
    - Required extensions: C/C++, C/C++ Extension Pack, CMake, CMake Tools
- A Java 8 development kit (JDK)
  - [Oracle](https://www.oracle.com/fr/java/technologies/downloads)
  - [Open SDK Temurin](https://adoptium.net/temurin/releases/)
- A MPI Development Kit:
  - Windows: [MSMPI SDK](https://winstall.app/apps/Microsoft.msmpisdk)
  - Linux and MacOs: [MPICH](https://www.mpich.org/)
- Git
  - Windows: [Git for Windows](https://gitforwindows.org/)
    - Includes Git Bash and Terminal
- Python distribution with `pip` tool installed
  - For example: [Anaconda Python Distribution](https://anaconda.org/)

## Quick Setup

### 1) Create and configure a public-private key pair for GitHub
```bash
# Use Git Bash in windows
> ssh-keygen -t ed25519 -C "your@email.com"
```
Copy the contents of the file containing the public key: `~/.ssh/id_ed25519.pub`. Then, in GitHub, click your icon and go to _Settings_. There go to the _SSH and GPG_ section and clic on "New SSH key". Then copy the contents of your public key in the input text.

### 2) Clone the repository
Open a terminal and execute
```bash
> git clone git@github.com:KhiopsML/khiops.git
```
### 3) Install pre-commit
```bash
pip install pre-commit
pre-commit install
```


### 4) Compile
#### 4.1) In Visual Studio Code
Make sure you have installed the extension mentioned [above](#system-requirements)
#### 4.2) In Visual Studio 2022
#### 4.3) From the command line
