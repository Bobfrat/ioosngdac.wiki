> [Wiki](https://github.com/kerfoot/ioosngdac/wiki) ▸ **NetCDF File Format Description**

#Contents#
+ [Global Attributes](#global-attributes)
+ [Variables](#variables)
+ [Variable Attributes](#variable-attributes)

##Global Attributes##

<dl>
<dt><b>Conventions</b>:</dt>
<dd>
Version of the Climate and Forecast metadata conventions followed by the file format specification.
</dd>
<dd>
<b>Value</b>: "CF-1.6"
</dd>

<dt><b>Metadata_Conventions</b>:</dt>
<dd>
Unidata NetCDF group's Attribute Conventions for Dataset Discovery.  These conventions identify and define a list of NetCDF global attributes recommended for describing a NetCDF dataset to discovery systems such as Digital Libraries. Software tools will use these attributes for extracting metadata from datasets, and exporting to Dublin Core, DIF, ADN, FGDC, ISO 19115 etc. metadata formats.
</dd>
<dd>
<b>Value</b>: "CF-1.6, Unidata Dataset Discovery v1.0"
</dd>

<dt><b>acknowledgement</b>:</dt>
<dd>
String used to properly acknowledge use of the data.
</dd>
<dd>
<b>Example</b>: "This work supported by funding from NOAA"
</dd>

<dt><b>comment</b>:<dt>
<dd>
Free-form field used to provide additional information on the data set
</dd>

<dt><b>contributor_name</b>:</dt>
<dd>
A comma separated list of contributors to this data set.
</dd>
<dd>
<b>Example</b>: "Jerry Garcia, Bob Weir, Bill Graham"
</dd>

<dt><b>contributor_role</b></dt>
<dd>
A comma separated list of the roles of those specified using the <b>contributor_name</b> attribute.
</dd>
<dd>
<b>Example</b>: "Principal Investigator, Principal Investigator, Data Manager"
</dd>

<dt><b>creator_email</b>:</dt>
<dd>
Email address for person who collected the data.
</dd>
<dd>
<b>Example</b>: "jgarcia@syf.edu"
</dd>

<dt><b>creator_url</b>:</dt>
<dd>
URL for person who collected the data
</dd>
<dd>
<b>Example</b>: "http://department.institution.edu/~jgarcia"
</dd>

<dt><b>date_created</b>:</dt>
<dd>
Creation date of the file.  Use ISO8601 for date and time
</dd>
<dd>
<b>Example</b>: "1977-05-08T20:00:00Z"
</dd>

<dt><b>date_issued</b>:</dt>
<dd>
The date on which this data was formally issued.  Use ISO8601 for date and time.
</dd>
<dd>
<b>Example</b>: "1977-05-09T00:00:00Z"
</dd>

<dt><b>date_modified</b>:</dt>
<dd>
Modification date of the file, if any.  Use ISO8601 for date and time.
</dd>

<dt><b>format_version</b>:</dt>
<dd>
NetCDF file format version
</dd>
<dd>
<b>Value</b>: "IOOS_Glider_NetCDF_Flat_v1.0.nc"
</dd>

<dt><b>history</b>:</dt>
<dd>
Specify program(s) used to create the file as well as changes made to the file.
</dd>
<dd>
<b>Example</b>: "/bin/writeIoosNc.py"
</dd>

<dt><b>id</b>:</dt>
<dd>
A human readable unique identifier for data set.  We recommend using the <b>trajectory</b> variable string name, which must have the following format:
<br />
<b>glider-YYYYmmddTHHMM</b>.
<br />
Where <b>glider</b> is the name of the glider and <b>YYYYmmddTHHMM</b> is the deployment date/time.
</dd>
<dd>
<b>Example</b>: "ru30-20140101T0000"
</dd>

<dt><b>institution</b>:</dt>
<dd>
Institution of the person or group that collected the data.  This value should be identical to the "Operator" specified on the http://gliders.ioos.us deployment page.
</dd>
<dd>
<b>Example</b>: "Rutgers University"
</dd>

<dt><b>keywords</b>:</dt>
<dd>
A comma separated list of keywords coming from the <b>keywords_vocabulary</b>.
</dd>
<dd>
<b>Example</b>: "AUVS > Autonomous Underwater Vehicles, Oceans > Ocean Pressure > Water Pressure, Oceans > Ocean Temperature > Water Temperature, Oceans > Salinity/Density > Conductivity, Oceans > Salinity/Density > Density, Oceans > Salinity/Density > Salinity"
</dd>

<dt><b>keywords_vocabulary</b>:</dt>
<dd>
Identifies the controlled keyword vocabulary used to specify the values within the <b>keywords</b> attribute.
</dd>
<dd>
<b>Example</b>: "GCMD Science Keywords"
</dd>

<dt><b>license</b>:</dt>
<dd>
Describe the restrictions to data access and distribution.
</dd>
<dd>
<b>Example</b>: "This data may be redistributed and used without restriction.  Data provided as is with no expressed or implied assurance of quality assurance or quality control."
</dd>

<dt><b>metadata_link</b>:</dt>
<dd>
This attribute provides a link to a complete metadata record for this data set or the collection that contains this data set.
</dd>

</dl>
##Variables##

<table>
<thead>
<tr>
<th>Variable</th>
<th>Dimension</th>
<th>Data Type</th>
<th>Size</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td id="profile_id"><b>profile_id</b></td>
<td>None</td>
<td>Integer</td>
<td>Scalar</td>
<td>Unique identifier for the profile.  The numbering must begin at 1 and is incremented for each successive profile contained in the trajectory.  The ordering of the numbering does not necessarily correspond to the profile's temporal position in the trajectory.</td>
</tr>
</tbody>
</table>

##Variable Attributes##