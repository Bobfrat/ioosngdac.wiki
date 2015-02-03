> [Wiki](https://github.com/kerfoot/ioosngdac/wiki) ▸ **NGDAC File Submission Process**

This page provides a detailed description of the end-to-end process of becoming a data provider, registering new glider deployments and submitting [NetCDF](https://github.com/kerfoot/ioosngdac/wiki/NetCDF-File-Format-Description) files to the <b>U.S. IOOS National Glider Data Assembly Center</b>.

Following a __thorough__ reading, all additional questions/concerns/suggestions should be directed to:

    ioos.glider.data@noaa.gov

#Contents#

+ [Data Provider Registration](#data-provider-registration)
+ [New Deployment Registration](#new-deployment-registration)
+ [Submission of NetCDF Files](#submission-of-netcdf-files)
+ [Deployment Status and Dataset Archiving](#deployment-status-and-dataset-archiving)

##Data Provider Registration##

You must register as a data provider and receive a user account in order to contribute data sets to the <b>U.S. IOOS National Glider Data Assembly Center</b>.  The following contact information:

+ Contact name
+ Contact organization
+ Email address
+ Telephone number
 
must be sent to either:

<b>
John Kerfoot  
Institute of Marine & Coastal Sciences  
Rutgers University    
(848) 932-3344
</b>

or

<b>
Luke Campbell  
Applied Science Associates   
(401) 789-6224
</b>

Once this information is received, a user account will be created for the specified data provider.  <b>This request typically takes ~24 hours to be fulfilled</b>.

##New Deployment Registration##

New deployment registration is a __2-step__ process:

1. Acquire a [WMO id](http://www.wmo.int/pages/prog/amp/mmop/buoy-ids.html) id for the glider.
2. Register the deployment with the <b>NGDAC</b>.

###Requesting a WMO ID###

In order for the datasets to be released to the [Global Telecommunication System](http://www.wmo.int/pages/prog/www/TEM/index_en.html), the glider must be assigned a <b>WMO ID</b>.  All <b>WMO ID</b> requests should be forwarded to the contacts listed [above](#data-provider-registration).

The following information must be provided for each request:
+ Data provider
+ Glider name
+ Approximate deployment date
+ Approximate deployment location (GPS coordinates)

Once the request is received, it will be forwarded to the [National Data Buoy Center](http://www.ndbc.noaa.gov/) and the assigned <b>WMO ID</b> will be sent to the requestor/data provider.

###Deployment Creation###

We've created a [web page](http://54.91.88.156/) to simplify this task.  Once you've logged in using your data provider credentials (top right of the page), click the __Your__ __Missions__ link.  This will take you to the deployment registration form.  You must specify a unique deployment name using the following convention:

<b>GLIDER-YYYYmmddTHHMM</b>

Enter the WMO id assigned to this glider for the new deployment in the form element.  Click __Register__ __Deployment__ to create the deployment.  This creates a directory, using the specified deployment name, on the ftp server.  This is the directory that the NetCDF files must be uploaded to via ftp.

After the deployment has been registered, you can click on the deployment name to take you to the deployment metadata page.  Information on the deployment (i.e.: __operator__ __name__ and __deployment__ __start__ __date__ and __location__) should be filled in.  Once the deployment has been completed (glider recovered), click the __Completed__ check box to denote that the data is ready for archiving by [NODC](http://www.nodc.noaa.gov).

##Submission of NetCDF Files##

The data provider user account provides ftp push access to the user's home directory:

`$USERNAME/upload`

where *$USERNAME* is the user name for the account.

New NetCDF files should be uploaded to the directory [created above](#deployment-creation).

`$USERNAME/upload/GLIDER-YYYYMMDDThhmm`

Please remember to use the [proper](https://github.com/ioos/ioosngdac/wiki/NGDAC-NetCDF-File-Format-Version-2#file-naming-conventions) file naming convention.

The resulting deployment directory structure will look something like this:

    USERNAME/upload/GLIDER-YYYYMMDDThhmm
        profile1.nc
        profile2.nc
        profile3.nc
        ...

A generic [ftp script](https://github.com/kerfoot/ioosngdac/blob/master/util/ncFtp2ngdac.pl), written in [Perl](http://www.perl.org/) is contained in the repository and may be used to upload the files to the __NGDAC__.  The script requires the following Perl non-core modules:
+ [Readonly](http://search.cpan.org/~roode/Readonly-1.03/Readonly.pm)
+ [Net::FTP](http://search.cpan.org/~shay/libnet-1.25/Net/FTP.pm)

__You must specify your credentials in the $USER and $PASS variables contained in the script__.  

Please email John Kerfoot (IMCS/Rutgers University) with any questions regarding the script.

##Deployment Status and Dataset Archiving##

Once a glider deployment is <b>completed</b>, the dataset is added to the [National Ocean Data Center's](http://www.nodc.noaa.gov/) national ocean archive.  <b>It is the responsibility of the individual data provider to mark the deployment as completed before it will be archived NODC</b>.  A deployment is marked as complete by checking the <b>Completed</b> checkbox on the individual deployment creation page.  Once this box has been checked, an [md5 checksum](http://en.wikipedia.org/wiki/MD5) is generated on the trajectory NetCDF file and the dataset is added to the <NODC> archive.