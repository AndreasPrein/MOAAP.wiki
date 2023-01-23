# Introduction

Welcome to the Multi Object Analysis of Atmospheric Phenomenon (MOAAP) wiki!
MOAAP was designed to identify and track a maximum number of atmospheric phenomena with a minimum set of input variables. The current version is able to identify fronts, mesoscale convective systems, tropical and extratropical cyclones, anticyclones, and atmospheric rivers. All relevant functions are in the [Tracking_Functions.py](https://github.com/AndreasPrein/MOAAP/blob/main/Tracking_Functions.py) python program. We currently work on a reference paper that describes the code and exemplifies its usage. This paper will be shared here once it is submitted.

# Usage

**`MultiObjectIdentification(DATA_all, Lon, Lat, Time, dT, Mask, **kwargs)`**

`DATA_all` \
    numpay.array [time, lat, lon, variable] \
    the order of variables has to be V850, U850, T850, Q850, SLP, IVTE, IVTN, PR, Tb \
    - V850 ... 850 hPa zonal windspeed [m/s] \
    - U850 ... 850 hPa meridional windspeed [m/s] \
    - T850 ... 850 hPa air temperature [K] \
    - Q850 ... 850 hPa water vapor mixing ratio [g/kg] \
    - SLP  ... pressure at sea level [Pa] \
    - IVTE ... zonal integrated vapor transport [kg m-1 s-1] \
    - IVTN ... meridional integrated vapor transport [kg m-1 s-1] \
    - PR   ... precipitation at the surface [mm/time] with time being the temporal resolution of the data (e.g., hour) \
    - Tb   ... brightness temperature [K]

`Lon`\
numpay.array [lat, lon]\                
2D center locations of grid longitudes (must be on a regular grid)

`Lat`\
numpay.array [lat, lon]\                
2D center locations of grid latitudes (must be on a regular grid)

`Time`\
pandas.date_range [time]\
pandas date_range vector containing time stamps for each time

`dT`\
integer\
temporal frequency of data [hours]

`Mask`\
numpay.array [lat, lon]\      
mask with dimensions [lat,lon] defining the analysis region as `1` and the background as `0`

****kwargs**

    DataName = ''                  string - name of the processed dataset
    OutputFolder=''                string  - output directory path
    SmoothSigmaP = 0               float - standard deviation of Gaussian filter for precipitation smoothing
    Pthreshold = 2                 float - precipitation threshold [mm/hours]
    MinTimePR = 4                  integer - minimum lifetime of precipitation features [hours]
    MinAreaPR = 5000               float - minimum area of precipitation features [km^2]
    MinTimeMS = 9                  integer - minimum lifetime for moisture stream [hours]
    MinAreaMS = 100000             float - minimum area of moisture stream [km^2]
    MinMSthreshold = 0.13          float - threshold for moisture stream [g*m/g*s]
    MinTimeCY = 12                 integer - minimum lifetime of cyclone [hours]
    MaxPresAnCY = -8               float - pressure threshold for cyclone anomaly [hPa]
    MinTimeACY = 12                integer - minimum lifetime of anticyclone [hours]
    MinPresAnACY = 6               float - pressure threshold for anti cyclone anomaly [hPa]
    MinAreaFR = 50000              float - minimum size of frontal zones [km2]
    front_treshold = 1             float - frontal parameter threshold for masking frontal zones []
    SmoothSigmaC = 0               float - standard deviation of Gaussian filter for brightness temperatures []
    Cthreshold = 241               float - brightness temperature threshold for cloud tracking [K]
    MinTimeC = 4                   integer - minimum lifetime of ice cloud shields [hours]
    MinAreaC = 40000               float - minimum area of ice cloud shields [km^2]
    IVTtrheshold = 500             float - integrated water vapor transport threshold for atmospheric river (AR) detection [kg m-1 s-1]
    MinTimeIVT = 9                 integer - minimum lifetime of ARs [hours]
    AR_MinLen = 2000               float - minimum length of an AR [km]
    AR_Lat = 20                    float - absolute latitude of an AR centroid (ARs have to be poleward of this latitude) [|degrees|]
    AR_width_lenght_ratio = 2      float - minimum length to width ratio of ARs []
    TC_Pmin = 995                  float - minimum pressure for tropical cyclone (TC) detection [hPa]
    TC_lat_genesis = 35            float - maximum latitude (absolute value) for TC genesis [|degree|]
    TC_lat_max = 60                float - maximum latitude for TC existence [|degree|]
    TC_deltaT_core = 0             float - minimum degrees difference between TC core and surrounding [K]
    TC_T850min = 285               float - minimum temperature of TC core at 850 hPa [K]
    TC_minBT = 241                 float - minimum average cloud top brightness temperature of TC cloud shield [K]
    MCS_Minsize = 5000             float - minimum size of MCS precipitation area [km^2] 
    MCS_minPR = 15                 float - minimum threshold for peak precipitation [mm/h]
    CL_MaxT = 215                  float - brightness temperature has to be lower than this threshold at least once in MCS lifetime[K]
    CL_Area = 40000                float - MCS cloud shield hast to be larger than this threshold for at least `MCS_minTime` consecutive hours [km^2]
    MCS_minTime = 4                integer - minimum lifetime of MCS [hours]


# Output

The `MultiObjectIdentification` function does not return any results but rather stores the outputs in the `OutputFolder` that can be provided as a keyword (default is the working directory).

The following output files are written:

* NetCDF file that contains all objects (integer labeled masks) and original fields that are thresholded. This file can be used to calculate all phenomena characteristics if the user desires.\
\
`YYYYMM`_`DataName`_ObjectMasks_dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.nc

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified anticyclones.\
\
ACY_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified mesoscale cloud fields.\
\
Clouds_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified cyclones (tropical and extratropical).\
\
CY_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified IVT objects (ARs are a subset of these objects).\
\
IVT_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified moisture stream objects. Moisture streams are derived from 850 hPa horizontal moisture flux and can be used as a proxy for identifying ARs if IVT is not available from the model output.\
\
MS850_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl

* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the characteristics of all identified mesoscale precipitation areas (MCSs are a subset of these).\
\
PR_`YYYYMM`_`DataName`dt-`dT`h_PRTr-`Pthreshold`_PRS-`SmoothSigmaP`_ARt-`MinTimeIVT`_ARL-`AR_MinLen`_CYt-`MinTimeCY`_FRA-`MinAreaFR`_CLS-`SmoothSigmaC`_CLT-`Cthreshold`_CLt-`MinTimeC`_CLA-`MinAreaC`_IVTTr-`IVTtrheshold`_IVTt-`MinTimeIVT`.pkl


* [Python pickle](https://docs.python.org/3/library/pickle.html) file that contains the tracks (time, lat, lon of pressure center) of all tropical cyclones.\
\
`YYYYMM`_TCs_tracks.pkl


# Important notes

We recommend that the temporal resolution of the input data must be at least 3-hourly for variables related to MCS tracking (brightness temperature and precipitation) and at least 6-hourly for all other variables. Higher temporal resolution will result in better performance of tracking objects. 

The current version of MOAAP only identifies but does not track frontal zones since those are often short-lived, fast moving, skinny features that are hard to track even at hourly output frequencies. Model output at ~10 minute intervals would be needed to follow fronts over time.

Some of the climatological object characteristics have known biases such as high frontal frequencies in areas of complex topography. Those biases are discussed in the MOAAP reference paper that will be shared here once it is submitted.
