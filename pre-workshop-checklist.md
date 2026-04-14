# Pre-Workshop Checklist

This page contains all prerequisites and setup requirements for the NGIAB Calibration workshop.

## Knowledge and Experience

It is recommended that participants have:

* Familiarity with using Python
* Experience with Git and GitHub for version control
* Some prior knowledge of Docker concepts and basic commands
* Comfort working with a command line/terminal interface
* Prior exposure to the NextGeneration Water Resource Modeling Framework (NextGen Framework) OR completion of/familiarity with the NGIAB 101 workshop content (see [NGIAB 101 Workshop Materials](https://github.com/CIROH-UA/training-NGIAB-101.git))

## Required Software

### Minimum Requirements

All participants need:
* **[Docker](https://docs.docker.com/engine/install/)** - For running containerized environments
* **[UV](https://docs.astral.sh/uv/getting-started/installation/)** - Python package and project manager

### Installation Instructions

<details>
<summary><strong>🐧 Linux Installation</strong></summary>

#### Install Docker
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
# Log out and back in, or restart your session
```

#### Install UV
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
#To add $HOME/.local/bin to your PATH, either restart your shell or run:
    source $HOME/.local/bin/env #(sh, bash, zsh)
    #source $HOME/.local/bin/env.fish (fish)
```

#### Verify Installation
```bash
docker --version
uv --version
```
</details>

<details>
<summary><strong>🍎 macOS Installation</strong></summary>

#### Install Docker
1. Download [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
2. Install and start Docker Desktop

#### Install UV
```bash
# Using Homebrew (recommended)
brew install uv

# Or using curl
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### Verify Installation
```bash
docker --version
uv --version
```
</details>

<details>
<summary><strong>🪟 Windows (WSL2) Installation</strong></summary>

#### Enable WSL2
1. Open PowerShell as Administrator and run:
```powershell
wsl --install
```
2. Restart your computer
3. Set up your Linux distribution (Ubuntu recommended)

#### Install Docker Desktop
1. Download [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
2. Install with WSL2 backend enabled
3. In Docker Desktop settings, ensure "Use the WSL 2 based engine" is checked

#### Install UV (in WSL2 terminal)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
#To add $HOME/.local/bin to your PATH, either restart your shell or run:
    source $HOME/.local/bin/env #(sh, bash, zsh)
    #source $HOME/.local/bin/env.fish (fish)
```

#### Verify Installation (in WSL2)
```bash
docker --version
uv --version
```
</details>

### Additional Software (Optional)

For those who prefer to use their local machine or want a complete development environment:

* **Git**: For cloning repositories
* **Python 3.11+**: While not required (UV handles Python), useful for local development
* **IDE or Code Editor**: Your preferred editor (e.g., VSCode, PyCharm, Sublime Text, Vim)

## Workshop Access

### Jetstream Virtual Machines

Workshop participants will be provided with access to a Virtual Machine (VM) on NSF Jetstream, which will have all necessary software and packages pre-installed.

**Important**: Detailed instructions for accessing the VM will be emailed to registered attendees before the conference.

To connect to your Jetstream instance:
```bash
ssh -L 5906:localhost:5906 exouser@IP-ADDRESS #000.000.000.000
```

### Local Setup Option

If you prefer to use your local machine:

0. **Create your own data**
   ```bash
   uvx --from ngiab_data_preprocess cli -i gage-10154200 --start 2007-10-01 --end 2013-09-30 -srf --source aorc
   # the last line of the output will give you the folder
   #2025-06-17 10:04:01,856 - INFO - Output folder: file:////mnt/cal_testing/gage-10154200
   ```

1. **(Backup) Download workshop data**:
   ```bash
   wget https://communityhydrofabric.s3.us-east-1.amazonaws.com/example_data/provo-10154200.tar.gz
   tar -xzf provo-10154200.tar.gz
   ```
   or [click here to download](https://communityhydrofabric.s3.us-east-1.amazonaws.com/example_data/provo-10154200.tar.gz)

2. **Pre-download Docker image** (optional, speeds up first run):
   ```bash
   docker pull awiciroh/ngiab-cal
   ```

## Optional Accounts

* **GitHub account**: For accessing repositories and potential collaborative tasks

## Verification Steps

Before the workshop, please verify your setup:

1. **Check Docker is running**:
   ```bash
   docker run hello-world
   ```

2. **Check UV is installed**:
   ```bash
   uvx --version
   ```

3. **Test the tools** (optional):
   ```bash
   # This will download and run a quick test
   uvx ngiab-cal --help
   ```

## Troubleshooting

Having issues with setup? Check our [Troubleshooting Guide](Troubleshooting) or [contact us](Contact-and-Acknowledgment) for help.

[Back to Home](Home)
