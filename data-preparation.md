# Step for preparing Data and Create Initial Configurations with `NGIAB_data_preprocess`

## 1. Prepare Hydrofabric Data [GPKG]

This involves preparing the network and catchment information that defines the spatial domain of the model. The hydrofabric data used as a base for this workshop is the [v2.2 CONUS Hydrofabric](https://lynker-spatial.s3-us-west-2.amazonaws.com/hydrofabric/v2.2/conus/conus_nextgen.gpkg). Further details on its data model and sources can be found [here](https://lynker-spatial.s3-us-west-2.amazonaws.com/hydrofabric/v2.2/hfv2.2-data_model.html)

The [`tools/NGIAB_data_preprocess`](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools) tool manages the subsetting of this hydrofabric for the specific area of interest and prepares essential model inputs such as soil characteristics, land surface properties, catchment attributes, and flowpath (channel) properties.

## 2. Prepare Forcing Data [Hydro-Met]

This step involves preparing the meteorological and other input datasets required to drive the hydrological model. The [`tools/NGIAB_data_preprocess`](https://github.com/skoriche/EWRI2026_NextGen_Workshop/tree/main/tools) tool is utilized for processing various forcing data sources.

For this workshop, primary forcing data sources include:
- [AORC 1km gridded data](https://noaa-nws-aorc-v1-1-1km.s3.amazonaws.com/index.html)
- [NWM Retrospective v3 forcing data](https://noaa-nwm-retrospective-3-0-pds.s3.amazonaws.com/index.html#CONUS/zarr/forcing/)


## 3. Create Configurations/Realizations

Once the core data is processed, this stage focuses on generating the specific configuration files that NextGen models require to run:
- Preparing initial conditions for the model
- Defining the NextGen modules configuration (often in a `realization.json` file)
- Setting up the routing configuration (e.g., `troute.yaml`)
- Establishing per-catchment model component configurations

### CLI Command Example for NGIAB_data_preprocess

```bash
# Example: Prepare data for USGS gage 02450250 for Jan 1, 2022, to Feb 28, 2022, using AORC source,
uvx ngiab-prep -i gage-02450250 --start 2022-01-01 --end 2022-02-28 -sfr --source aorc 
```

### CLI Command Example for map selection

```bash
# Example: Prepare data for USGS gage 02450250 for Jan 1, 2022, to Feb 28, 2022, using AORC source,
uvx --from ngiab-prep map_app
```


[Back to Home](Home)
