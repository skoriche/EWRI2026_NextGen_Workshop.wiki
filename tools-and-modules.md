# Tools and Modules

This workshop leverages containerized environments and Python CLI tools to ensure consistency and ease of use. The NGIAB ecosystem uses four main tools working together to execute the complete calibration workflow.

> 💡 **Just want to get started?** The [Quickstart Guide](Quickstart-Guide) shows you how to use these tools without needing to install them!

## Overview

The calibration workflow uses **two Python CLI tools** and **two Docker images** that work seamlessly together:

```mermaid
sequenceDiagram
    actor Researcher
    Researcher-->>+ngiab-cal(cli): Prepared data
    Note over Researcher,ngiab-cal(cli): From s3, preprocessor, etc
    Researcher-->>ngiab-cal(cli): Calibration params
    Note over ngiab-cal(docker),ngiab(docker): This is a single docker container<br/>ngiab with ngen-cal installed in it
    ngiab-cal(cli)->>+ngiab-cal(docker): Data with calibration config
    loop update model params
        ngiab-cal(docker)->>+ngiab(docker): run ngen calibration
        ngiab(docker)->>-ngiab-cal(docker): simulation results
    end
    ngiab-cal(docker)->>+ngiab(docker): run ngen validation
    ngiab(docker)->>-ngiab-cal(docker): simulation results
    ngiab-cal(docker)->>-ngiab-cal(cli): Calibrated model parameters
    ngiab-cal(cli)-->>-Researcher: Calibrated parameters

```

## 1. NGIAB-Data-Preprocess (Python CLI)

**What it does**: Prepares all the data needed to run a NextGen simulation by creating a complete "run package."

**Key Features**:
- Subsets hydrofabric data for your area of interest
- Downloads and processes meteorological forcing data
- Creates model configuration files
- Sets up catchment-specific parameters

**Data Sources**:
- **Hydrofabric**:
  -[Community HF (based on lynker-spatial v2.2)](https://communityhydrofabric.s3.us-east-1.amazonaws.com/hydrofabrics/community/conus_nextgen.tar.gz) [more information](https://github.com/CIROH-UA/community_hf_patcher)
  -[lynker-spatial v2.2 CONUS Hydrofabric](https://lynker-spatial.s3-us-west-2.amazonaws.com/hydrofabric/v2.2/conus/conus_nextgen.gpkg)
- **Forcing Data**:
  - [NWM Retrospective v3](https://noaa-nwm-retrospective-3-0-pds.s3.amazonaws.com/index.html#CONUS/zarr/forcing/)
  - [AORC 1km gridded data](https://noaa-nws-aorc-v1-1-1km.s3.amazonaws.com/index.html)

**Example Usage**:
```bash
uvx ngiab-prep -i gage-10154200 --start 2022-01-01 --end 2022-02-28 -sfr --source aorc -o my_data_package
```

## 2. NGIAB-Cal (Python CLI)

**What it does**: Automates the setup and execution of model calibration using the [NGIAB folder structure](https://docs.ciroh.org/training-NGIAB-101/data-preparation.html#nextgen-run-directory-structure-ngen-run).

**Key Features**:
- Creates calibration configurations automatically
- Manages warmup, calibration, and validation periods
- Runs calibration using Docker containers
- Copies calibrated parameters back to model configurations
- Generates performance plots and metrics

**Calibration Algorithm**: Uses Dynamic Dimensioned Search (DDS) for parameter optimization.

**Example Usage**:
```bash
# Set up calibration
uvx ngiab-cal /path/to/data -g 10154200

# Run calibration with 100 iterations
uvx ngiab-cal /path/to/data -g 10154200 --run -i 100
```

## 3. NGIAB Docker Image

**What it does**: Provides a containerized NextGen framework environment with all dependencies pre-installed.

**Contains**:
- NextGen executable and libraries
- Supporting tools and scripts
- All required system dependencies
- Optimized runtime environment

**Docker Hub**: `awiciroh/ciroh-ngen-image`

**Usage**: Automatically used by the Python CLI tools when you use the `--run` flag.

## 4. NGEN-Cal Docker Image

**What it does**: Specialized container for running the calibration algorithms and analysis.

**Contains**:
- NGEN-Cal calibration software
- Parameter optimization algorithms (DDS)
- Analysis and plotting tools
- Statistical evaluation functions

**Docker Hub**: `awiciroh/ngiab-cal:devcon25`

**Usage**: - Automatically launched by `ngiab-cal` when running calibrations.
 - Manual usage via docker run command

## How They Work Together

The tools follow a logical sequence:

1. **Data Preparation**: `NGIAB-Data-Preprocess` creates a complete data package
2. **Calibration Setup**: `NGIAB-Cal` configures the calibration environment
3. **Model Execution**: `NGIAB Docker Image` runs NextGen simulations
4. **Parameter Optimization**: `NGEN-Cal Docker Image` performs the calibration
5. **Results Processing**: Generated outputs include plots, metrics, and updated configurations

## Installation Requirements

**Minimal Setup** (for workshop use):
- [Docker](https://docs.docker.com/engine/install/)
- [UV](https://docs.astral.sh/uv/getting-started/installation/)

**That's it!** The Python packages are automatically downloaded and run using `uvx`, and Docker images are automatically pulled when needed.

## Advanced Usage

### Development Mode

If you want to modify the tools, see [Development Setup](Development-Setup) for:
- Building custom Docker images
- Installing tools locally for development
- Understanding tool interactions
- Creating modified workflows

### Tool Interaction Diagram

```mermaid
flowchart TD
    subgraph "Python CLI Tools"
        A[ngiab_data_preprocess]
        B[ngiab-cal]
    end

    subgraph "Docker Images"
        E[NGIAB Image<br/>NextGen Framework]
        F[NGEN-Cal Image<br/>Calibration Tools]
    end

    subgraph "Build Sources"
        C[NGIAB-CloudInfra<br/>Docker Build]
        D[ngen-cal<br/>Calibration Code]
    end

    A -->|"--run command"| E
    B -->|"--run command"| F
    C -->|"builds"| E
    E -->|"base for"| F
    D -->|"builds + installs"| F

    style A fill:#d8a0df,stroke:#333,stroke-width:2px
    style B fill:#a0c4ff,stroke:#333,stroke-width:2px
    style C fill:#a0dfa0,stroke:#333,stroke-width:2px
    style D fill:#ffb6a0,stroke:#333,stroke-width:2px
    style E fill:#f0f0f0,stroke:#333,stroke-width:2px
    style F fill:#f0f0f0,stroke:#333,stroke-width:2px
```

## Troubleshooting

**Common Issues**:

- **Docker permission errors**: [Add your user to the docker group and restart your terminal](https://docs.docker.com/engine/install/linux-postinstall/)
- **UV command not found**: Restart terminal after installation
- **Slow downloads**: Docker images are large (~1-2GB each)
- **Memory issues**: Ensure Docker has sufficient memory allocated (4GB+)
- **File permission issues**: Ngiab runs as root and ngiab-cal runs as user 1000:1000 by default
  - To fix a folder's permissions, run `chown -R $USER:$USER /path/to/data`
  - To stop it happening in the first place, add `--user $(id -u):$(id -g)` to your docker run command

**Getting Help**:
- Check [Step-by-Step Instructions](Step-by-Step-Instructions) for detailed guidance
- Review error logs in calibration output directories
- See [Contact](Contact) for support options

---

**Ready to use these tools?** Head to the [Quickstart Guide](Quickstart-Guide) to start your first calibration!

[Back to Home](Home)
