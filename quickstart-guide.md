# Quickstart Guide

Get up and running with the NGIAB calibration workshop in minutes. This guide provides the essential steps to run your first calibration using pre-prepared data.

## Prerequisites

You'll need [Docker](https://docs.docker.com/engine/install/) and [UV](https://docs.astral.sh/uv/getting-started/installation/) installed. Expand the section below for your operating system if you need installation help.

<details>
<summary><strong>🐧 Linux Installation</strong></summary>

### Install Docker
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
# Log out and back in, or restart your session
```

### Install UV
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Restart your terminal or run:
source $HOME/.cargo/env
```

### Verify Installation
```bash
docker --version
uv --version
```
</details>

<details>
<summary><strong>🍎 macOS Installation</strong></summary>

### Install Docker
1. Download [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
2. Install and start Docker Desktop

### Install UV
```bash
# Using Homebrew (recommended)
brew install uv

# Or using curl
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Verify Installation
```bash
docker --version
uv --version
```
</details>

<details>
<summary><strong>🪟 Windows (WSL2) Installation</strong></summary>

### Enable WSL2
1. Open PowerShell as Administrator and run:
```powershell
wsl --install
```
2. Restart your computer
3. Set up your Linux distribution (Ubuntu recommended)

### Install Docker Desktop
1. Download [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
2. Install with WSL2 backend enabled
3. In Docker Desktop settings, ensure "Use the WSL 2 based engine" is checked

### Install UV (in WSL2 terminal)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Restart your terminal or run:
source $HOME/.cargo/env
```

### Verify Installation (in WSL2)
```bash
docker --version
uv --version
```
</details>

## Quick Start Steps

### 0. Connect to JetStream (ssh-ing)
To connect to your instance, use the following command in your Unix terminal:
```bash
ssh -L 5906:localhost:5906 exouser@IP-ADDRESS #000.000.000.000   
```

### 1. Get the Workshop Data

**On Jetstream Virtual Machines:**
```bash
cd /home/exouser/workshop/calibration/
```

**On Other Systems:**
```bash
# Download and extract the data
wget https://communityhydrofabric.s3.us-east-1.amazonaws.com/example_data/provo-10154200.tar.gz
tar -xzf provo-10154200.tar.gz
```

### 2. Create Calibration Configuration

```bash
# -g selects the gage in the hydrofabric, -i sets the number of iterations
uvx ngiab-cal provo-10154200 -g 10154200 -i 4
```

This command creates a `calibration` directory with all necessary configuration files for USGS gauge 10154200 (Provo River).

### 3. Run the Calibration

```bash
# Quick calibration with 4 iterations (good for testing)
uvx ngiab-cal provo-10154200 -g 10154200 --run -i 4

# Full calibration with 100 iterations (recommended)
uvx ngiab-cal provo-10154200 -g 10154200 --run -i 100
```

### 4. Monitor Progress

While calibration is running, you can monitor progress in another terminal:

```bash
# Watch the calibration log
tail -f provo-10154200/calibration/Output/Calibration_Run/ngen_*/ngen.log

# Check if calibration is complete
ls provo-10154200/calibration/Output/Calibration_Run/*_Calib_Run_Complete
```

### 5. View Results

Once complete, examine the calibration outputs:

```bash
# View calibration plots
ls provo-10154200/calibration/Output/Calibration_Run/ngen_*/Plot_Iteration/

# Check final parameters
cat calibration/Output/Calibration_Run/ngen_*/*_params_iteration.csv | tail -n 1

# View calibrated parameters file
cat provo-10154200/config/calibrated_params.json
```

## Understanding the Output

The calibration process generates several types of output:

- **Plots**: Located in `Plot_Iteration/` showing parameter evolution, hydrographs, and performance metrics
- **Parameters**: CSV files tracking parameter values through iterations
- **Performance**: Metrics showing how well the model matches observed data
- **Configurations**: Updated model configurations with calibrated parameters

## Next Steps

- **Examine Plots**: Look at the hydrograph and parameter plots to understand calibration performance
- **Adjust Parameters**: Edit `provo-10154200/calibration/ngen_cal_conf.yaml` to modify calibration settings
- **Run Validation**: The calibration automatically creates validation configurations
- **Apply Results**: Use the calibrated parameters in `provo-10154200/config/calibrated_params.json` for future runs

## Troubleshooting

**Docker Permission Issues (Linux):**
```bash
sudo usermod -aG docker $USER
# Log out and back in
```

**UV Command Not Found:**
```bash
# Restart terminal or run:
source $HOME/.cargo/env
```

**Calibration Fails:**
- Check Docker is running: `docker ps`
- Verify data structure: `ls -la config/ forcings/`
- Check logs: `tail calibration/Output/Calibration_Run/ngen_*/ngen.log`

---

For detailed explanations and advanced configurations, see the [Step-by-Step Instructions](Step-by-Step-Instructions).

[Back to Home](Home)
