# Steps for Configuring and Executing Calibration with `NGIAB-Cal`

## 1. Calibration Configuration Setup

This initial step involves using the `NGIAB-Cal` command-line interface (CLI) to prepare your project for calibration:

- **Copying Base Configurations:** `NGIAB-Cal` helps in copying the relevant `realization.json` and `troute.yaml` files from your base model setup into the calibration directory structure.
- **Preparing Calibration Directories:** The tool automates the creation of the specific directory layout required for the calibration workflow.
- **Generating Key Configuration Files:** `NGIAB-Cal` creates or places important configuration files that you will interact with.

Before running the calibration, you will typically need to edit one or more configuration files (e.g., `ngen_cal_conf.yaml` within the `calibration` directory) to define:
- Paths to observation data (e.g., `obs_hourly_discharge.csv`)
- Specifics of the calibration algorithm (e.g., DDS parameters)
- The parameters to be calibrated and their ranges
- Time periods for calibration and validation

## 2. Running the Calibration Simulation

After the configuration setup is complete and customized, you can initiate the calibration run:

- **Procedure:** Running the simulation can be done automatically by adding `--run` to the ngiab-cal command, or manually by running the docker command output by ngiab-cal.
- **Monitoring:** Progress can usually be monitored via log files generated in the output directories and console output.

### CLI Command Examples for NGIAB-Cal

```bash
# Create calibration configuration
uvx ngiab-cal /path/to/ngiab/data/folder -g USGS_GAGE_ID

# Create and run calibration (200 iterations)
uvx ngiab-cal /path/to/ngiab/data/folder -g USGS_GAGE_ID --run -i 200

# overwrite calibration configuration
uvx ngiab-cal /path/to/ngiab/data/folder -g USGS_GAGE_ID -f -i 150
```

## 3. Expected Directory Structure

After running the data preprocessing steps and subsequently setting up and executing a calibration run, you'll have a directory structure that organizes input configurations, intermediate files, and calibration outputs.

[View detailed directory structure example](Directory-Structure)



[Back to Home](Home)
