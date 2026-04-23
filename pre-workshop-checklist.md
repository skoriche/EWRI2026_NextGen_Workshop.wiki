# 📋 Pre-Workshop Checklist

This page outlines the prerequisites and setup requirements for the NGIAB ecosystem for EWRI 2026 NextGen Workshop.

## 🧠 Knowledge and Experience

It is recommended that participants have:

* **Python:** Familiarity with basic syntax and environments.
* **Version Control:** Experience with Git and GitHub.
* **Containerization:** Basic understanding of Docker concepts.
* **Terminal:** Comfort working with a command-line interface.
* **NextGen Framework:** Prior exposure to the NextGeneration Water Resource Modeling Framework (NextGen Framework) or familiarity with the NGIAB 101 content recommended (see [NGIAB 101 Workshop Materials](https://github.com/CIROH-UA/training-NGIAB-101.git))

## 💻 Hardware Requirements

* **Personal Laptop:** Participants must bring their own laptop with the software listed below pre-installed.
* **Power Adapter:** Don't forget your charger!
* **Internet:** Ensure your laptop can connect to the venue's Wi-Fi.

## 🛠 Required Software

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

#### Install WSL2
1. Open PowerShell as Administrator and run:
```powershell
wsl --install
```
> This command will enable the features necessary to run WSL and install the Ubuntu distribution of Linux. ([This default distribution can be changed](https://learn.microsoft.com/en-us/windows/wsl/basic-commands#install)).
2. Restart your computer
3. Set up your Linux distribution (Ubuntu recommended)

Full installation guide [learn.microsoft](https://learn.microsoft.com/en-us/windows/wsl/install)

#### Install Docker Desktop
1. Download [Docker Desktop for Windows](https://docs.docker.com/desktop/features/wsl/#turn-on-docker-desktop-wsl-2)
2. Install with WSL2 backend enabled
3. In Docker Desktop settings, ensure "Use the WSL 2 based engine" is checked

#### Install UV (in WSL2 terminal)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
#To add $HOME/.local/bin to your PATH, either restart your shell or run:
    source $HOME/.local/bin/env # (sh, bash, zsh)
    #source $HOME/.local/bin/env.fish (fish)
```

#### Verify Installation (in WSL2)
```bash
docker --version
uv --version
```

### How to find your linux home directory

On the left hand side -> Linux -> Ubuntu -> home -> username  
To add it to the sidebar, right-click pin to quick access 

![](./images/wsl_home_dir.png)

</details>

## Additional Software (Optional)

For those who prefer to use their local machine or want a complete development environment:

* **Git**: For cloning repositories
* **Python 3.11+**: Manual install is not required if using UV to handle Python
* **IDE or Code Editor**: Your preferred editor (e.g., VSCode, PyCharm, Sublime Text, Vim)

## ☁️ Cloud Infrastructure Access

### 2i2c access details [Available for this workshop]

> [!IMPORTANT]
> **2i2c Access:** Please check back here closer to the workshop date for specific 2i2c cloud environment login details.

## 💻 Personal [Local] Computer Setup Option

To use your local machine:

0. **Create your own data**
   ```bash
   uvx ngiab-prep -i gage-02450250 --start 2007-10-01 --end 2013-09-30 -srf --source aorc
   # the last line of the output will give you the folder e.g.
   # 2026-06-17 10:04:01,856 - INFO - Output folder: file:////home/username/ngiab_data_preprocess/gage-02450250
   # 2i2c 
   # 2026-06-17 10:04:01,856 - INFO - Output folder: file:////home/jovyan/ewri_cal/data/gage-02450250
   ```

1. **(Backup) Download workshop data**:
   ```bash
   wget https://ciroh-awi-ewri-data.s3.us-east-1.amazonaws.com/EWRI26_USGS_02450250.tar.gz
   tar -xzf EWRI26_USGS_02450250.tar.gz
   ```
   or [click here to download](https://ciroh-awi-ewri-data.s3.us-east-1.amazonaws.com/EWRI26_USGS_02450250.tar.gz)

2. **Pre-download Docker image** (optional, speeds up first run):
   ```bash
   docker pull awiciroh/ngiab-cal
   ```

---
# ✅ Verification Steps
---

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



[Back to Home](Home)
