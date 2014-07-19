This wiki is a collection of documents and resources describing the [NetCDF]() data format and data flow pathway to enable glider operators to submit real-time and delayed-mode glider data sets to the U.S. IOOS National Glider Data Assembly Center (__NGDAC__).

The goal of the __NGDAC__ is to provide individual glider operators with a mechanism for making glider data sets available to a variety of end-users via established web services and the [Global Telecommunication System](http://www.wmo.int/pages/prog/www/TEM/GTS/index_en.html).  The __NGDAC__ uses a simple [NetCDF]() file [specification]() to represent a single profile gathered by a glider.  Groups of these NetCDF files gathered during a deployment, also known as a __trajectory__, are uploaded to the __NGDAC__ via [ftp]().  Once they arrive at the __NGDAC__, the files are validated for compliance, aggregated into a single dataset representing the deployment/trajectory and distributed via [ERDDAP](http://coastwatch.pfeg.noaa.gov/erddap/information.html) and [THREDDS](http://www.unidata.ucar.edu/software/thredds/current/tds/TDS.html) end-points.  The data sets served by the __NGDAC__ provide access to the __trajectory/deployment__ data either as time-series or on a profile-by-profile basis.

The [National Data Buoy Center]() accesses the individual profiles from the __ERDDAP__ and __THREDDS__ servers, performs some quality checking of the data, encodes the profiles into [BUFR](http://en.wikipedia.org/wiki/BUFR) format and distributes the __BUFR__ messages to the [Global Telecommunication System](), making them available for assimilation by regional and global scale ocean forecasting models.

The following pages describe glider terminology, required file format, __NGDAC__ architecture and submission process for data providers to submit files to the __NGDAC__.

+ [Glider Background and Sampling Terminology](https://github.com/kerfoot/ioosngdac/wiki/Glider-Background-and-Sampling-Terminology)
+ [NetCDF file format description](https://github.com/kerfoot/ioosngdac/wiki/NetCDF-File-Format-Description)
+ [NGDAC Architecture](https://github.com/kerfoot/ioosngdac/wiki/NGDAC-Architecture)
+ [NGDAC NetCDF File Submission Process](https://github.com/kerfoot/ioosngdac/wiki/NGDAC-NetCDF-File-Submission-Process)

We recommend a thorough reading of the above documentation before beginning the data submission process.  Additional questions and information requests should be directed to:

    John Kerfoot
    Data Analyst/Systems Programmer
    Coastal Ocean Observation Lab
    Rutgers University
    71 Dudley Road
    New Brunswick, NJ 08901, USA
    kerfoot@marine.rutgers.edu
    (848) 932-3344

