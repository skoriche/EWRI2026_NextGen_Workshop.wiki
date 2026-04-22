# Tools and Modules

This workshop leverages containerized environments and Python CLI tools to ensure consistency and ease of use. The main calibration workflow uses four tools [two containerized based and two python CLI based]. An additional **SpotPy-based script (`ewri_cal`)** is also provided as an alternative — it's the only calibration option available on the 2i2c JupyterHub and can also be used locally. See section 5 below or the dedicated [NGIAB-Spotpy page](spotpy) for details.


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

## 1. [NGIAB-Data-Preprocess (Python CLI)](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools)

**What it does**: Prepares all the data needed to run a NextGen simulation by creating a complete "run package."

**Key Features**:
- Subsets hydrofabric data for your area of interest
- Downloads and processes meteorological forcing data
- Creates model configuration files
- Sets up catchment-specific parameters

**Data Sources**:
- **Hydrofabric**:
  - [Community HF (based on lynker-spatial v2.2)](https://communityhydrofabric.s3.us-east-1.amazonaws.com/hydrofabrics/community/conus_nextgen.tar.gz) [more information](https://github.com/CIROH-UA/community_hf_patcher)
  - [lynker-spatial v2.2 CONUS Hydrofabric](https://lynker-spatial.s3-us-west-2.amazonaws.com/hydrofabric/v2.2/conus/conus_nextgen.gpkg)
- **Forcing Data**:
  - [NWM Retrospective v3](https://noaa-nwm-retrospective-3-0-pds.s3.amazonaws.com/index.html#CONUS/zarr/forcing/)
  - [AORC 1km gridded data](https://noaa-nws-aorc-v1-1-1km.s3.amazonaws.com/index.html)

**Example Usage**:
```bash
uvx ngiab-prep -i gage-02450250 --start 2007-10-01 --end 2013-09-30 -sfr --source aorc
```

## 2. [NGIAB-Cal (Python CLI)](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools)

**What it does**: Automates the setup and execution of model calibration using the [NGIAB folder structure](./directory-structure.md) with all necessary configuration files to run a modified version of [ngen-cal](https://github.com/CIROH-UA/ngen-cal/tree/ngiab_cal).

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
uvx ngiab-cal /path/to/data -g 02450250

# Run calibration with 100 iterations
uvx ngiab-cal /path/to/data -g 02450250 --run -i 100
```

## 3. [NGIAB Docker Image](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools)

**What it does**: Provides a containerized NextGen framework environment with all dependencies pre-installed.

**Contains**:
- NextGen executable and libraries
- Supporting tools and scripts
- All required system dependencies
- Optimized runtime environment

**Docker Hub**: `awiciroh/ciroh-ngen-image`

**Usage**: Automatically used by the Python CLI tools when you use the `--run` flag.

## 4. [NGEN-Cal Docker Image](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools)

**What it does**: Specialized container for running the calibration algorithms and analysis.

**Contains**:
- NGEN-Cal calibration software
- Parameter optimization algorithms (DDS)
- Analysis and plotting tools
- Statistical evaluation functions

**Docker Hub**: `awiciroh/ngiab-cal`

**Usage**: 
- Automatically launched by `ngiab-cal` when running calibrations
- Manual usage via docker run command

## 5. [NGIAB-Spotpy / ewri_cal (Python script)](https://github.com/JoshCu/ewri_cal)

**What it does**: An alternative, script-first calibration tool built on [SpotPy](https://spotpy.readthedocs.io/), with every iteration streamed to TensorBoard.

> ⚠️ **Note**: This is the **only calibration option available on the workshop 2i2c Image** (the Docker-backed `ngiab-cal` workflow above does not run there). It also works locally as an alternative to `ngiab-cal`.

**Key Features**:
- Live TensorBoard dashboards: objective value (KGE/NSE/RMSE), per-parameter traces, periodic hydrographs
- Choice of DDS or SCE search algorithms
- Auto-selects backend: native MPI on 2i2c, Docker locally, optional experimental Rust backend
- All user-tunable settings (gage, dates, parameter ranges) live at the top of `main.py`
- Based on spotpy which provides many more calibration algorithms and objective functions.

> 📖 **Full guide**: [NGIAB-Spotpy wiki page](spotpy)

**Example Usage (on 2i2c)**:
First launch the image and open a new terminal on 2i2c.   

```bash
uv run python main.py
```

**Example Usage (local without jupyterlab)**:
```bash
git clone https://github.com/JoshCu/ewri_cal && cd ewri_cal && uv sync
uv run python main.py
tensorboard --logdir ~/logs   # in a second terminal
```
<details><summary>X86 only (no apple silicon macs) local jupyterlab execution</summary>


**Example Usage (local with jupyterlab)**:
Run the command below then got to [http://localhost:8888/](http://localhost:8888/) in a browser
```bash
docker run -p 8888:8888 awiciroh/ewri_cal jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --allow-root --NotebookApp.to
ken='' --NotebookApp.password=''
```
To add your own data, mount a data folder by adding this to the command above `-v "$HOME/ngiab_data_preprocess:/ewri_cal/data/"`
```bash
docker run -p 8888:8888 -v "$HOME/ngiab_data_preprocess:/ewri_cal/data/" awiciroh/ewri_cal jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --allow-root --NotebookApp.to
ken='' --NotebookApp.password=''
```
</details>



## How They Work Together

The tools follow a logical sequence:

1. **Data Preparation**: `NGIAB-Data-Preprocess` creates a complete data package
2. **Calibration Setup**: `NGIAB-Cal` configures the calibration environment
3. **Model Execution**: `NGIAB Docker Image` runs NextGen simulations
4. **Parameter Optimization**: `NGEN-Cal Docker Image` performs the calibration
5. **Results Processing**: Generated outputs include plots, metrics, and updated configurations



[Back to Home](Home)
