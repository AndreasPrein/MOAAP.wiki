# Introduction

Welcome to the Multi Object Analysis of Atmospheric Phenomenon (MOAAP) wiki!
MOAAP was designed to identify and track a maximum number of atmospheric phenomena with a minimum set of input variables. The current version is able to identify fronts, mesoscale convective systems, tropical and extratropical cyclones, anticyclones, and atmospheric rivers. All relevant functions are in the [Tracking_Functions.py](https://github.com/AndreasPrein/MOAAP/blob/main/Tracking_Functions.py) python program.

# Usage

The Python function that performs the data-processing, object identification and tracking, and calculates and saves object statistics is called `MultiObjectIdentification`. 

#### **`MultiObjectIdentification(DATA_all, Lon, Lat, Time, dT, Mask, **kwargs)`**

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
    MinAreaPR = 5000,              float - minimum area of precipitation features [km^2]
    # minimum Moisture Stream 
    MinTimeMS = 9,                 # minimum lifetime for moisture stream [hours]
    MinAreaMS = 100000,            # mimimum area of moisture stream [km2]
    MinMSthreshold = 0.13,         # treshold for moisture stream [g*m/g*s]
    # cyclone tracking
    MinTimeCY = 12,                # minimum livetime of cyclones [hours]
    MaxPresAnCY = -8,              # preshure thershold for cyclone anomaly [hPa]
    # anty cyclone tracking
    MinTimeACY = 12,               # minimum livetime of anticyclone [hours]
    MinPresAnACY = 6,              # preshure thershold for anti cyclone anomaly [hPa]
    # Frontal zones
    MinAreaFR = 50000,             # mimimum size of frontal zones [km2]
    front_treshold = 1,            # threshold for masking frontal zones
    # Cloud tracking setup
    SmoothSigmaC = 0,              # standard deviation of Gaussian filter for cloud tracking
    Cthreshold = 241,              # brightness temperature threshold for cloud tracking [K]
    MinTimeC = 4,                  # mimimum livetime of ice cloud shields [hours]
    MinAreaC = 40000,              # mimimum area of ice cloud shields [km2]
    # AR tracking
    IVTtrheshold = 500,            # Integrated water vapor transport threshold for AR detection [kg m-1 s-1]
    MinTimeIVT = 9,                # minimum livetime of ARs [hours]
    AR_MinLen = 2000,              # mimimum length of an AR [km]
    AR_Lat = 20,                   # AR centroids have to be poeward of this latitude
    AR_width_lenght_ratio = 2,     # mimimum length to width ratio of AR
    # TC detection
    TC_Pmin = 995,                 # mimimum pressure for TC detection [hPa]
    TC_lat_genesis = 35,           # maximum latitude for TC genesis [absolute degree latitude]
    TC_lat_max = 60,               # maximum latitude for TC existance [absolute degree latitude]
    TC_deltaT_core = 0,            # minimum degrees difference between TC core and surrounding [K]
    TC_T850min = 285,              # minimum temperature of TC core at 850hPa [K]
    TC_minBT = 241,                # minimum average cloud top brightness temperature [K]
    # MCs detection
    MCS_Minsize = 5000,            # minimum size of precipitation area [km2] 
    MCS_minPR = 15,                 # minimum precipitation threshold [mm/h]
    CL_MaxT = 215,                 # minimum brightness temperature in ice shield [K]
    CL_Area = 40000,               # minimum cloud area size [km2]
    MCS_minTime = 4                # minimum lifetime of MCS [hours]
    ):

