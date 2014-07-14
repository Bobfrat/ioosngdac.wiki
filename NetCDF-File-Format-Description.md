> [Wiki](https://github.com/kerfoot/ioosngdac/wiki) ▸ **NetCDF File Format Description**

#Contents#
+ [Global Attributes](#global-attributes)
+ [Variables](#variables)
+ [Variable Attributes](#variable-attributes)

##Global Attributes##

<table>
<thead>
<tr>
<th>Attribute</th>
<th>Fixed</th>
<th>Description</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><b>Conventions</b></td>
<td>Yes</td>
<td>NetCDF attributes for data discovery (CF)</td>
<td>"CF-1.6, Unidata Dataset Discovery v1.0"</td>
</tr>
<tr>
<td><b>Metadata_Conventions</b></td>
<td>Yes</td>
<td>NetCDF attributes for data discovery (ACDD)</td>
<td>"CF-1.6, Unidata Dataset Discovery v1.0"</td>
</tr>
<tr>
<td><b>acknowledgement</b></td>
<td>No</td>
<td>Text to use to properly acknowledge use of the data. (ACDD)</td>
<td>"This work supported by funding from ..."</td>
</tr>
<tr>
<td><b>comment</b></td>
<td>No</td>
<td>Provide useful additional information here. (ACDD and CF)</td>
<td></td>
</tr>
<tr>
<td><b>contributor_name</b></td>
<td>No</td>
<td>A comma separated list of contributors to this data set. (ACDD)</td>
<td>"Jerry Garcia, Bob Weir, Bill Graham"</td>
</tr>
<tr>
<td><b>contributor_role</b></td>
<td>No</td>
<td>A comma separated list of their roles. (ACDD)</td>
<td>"Principal Investigator, Principal Investigator, Data Manager"</td>
</tr>
<tr>
<td><b>creator_email</b></td>
<td>No</td>
<td>Email address for person who collected the data. (ACDD)</td>
<td>"jgarcia@domain.com"</td>
</tr>
<tr>
<td><b>creator_url</b></td>
<td>No</td>
<td>URL for person who collected the data. (ACDD)</td>
<td>"http://department.institution.edu/~jgarcia"</td>
</tr>
<tr>
<td><b>date_created</b></td>
<td>No</td>
<td>Creation date of the netCDF.  Use ISO8601 for date and time. (ACDD)</td>
<td>"1977-05-08T20:00:00Z"</td>
</tr>
<tr>
<td><b>date_issued</b></td>
<td>No</td>
<td>The date on which this data was formally issued.  Use ISO8601 for date and time. (ACDD)</td>
<td>"1977-05-09T00:00:00Z"</td>
</tr>
<tr>
<td><b>date_modified</b></td>
<td>No</td>
<td>Modification date of the netCDF, if any.  Use ISO8601 for date and time. (ACDD)</td>
<td>" "</td>
</tr>
<tr>
<td><b>format_version</b></td>
<td>Yes</td>
<td>NetCDF file format version</td>
<td>"IOOS_Glider_NetCDF_Flat_v1.0.nc"</td>
</tr>
</tbody>
</table>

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
<td><b>profile_id</b></td>
<td>None</td>
<td>Integer</td>
<td>Scalar</td>
<td>Unique identifier for the profile.  The numbering must begin at 1 and is incremented for each successive profile contained in the trajectory.  The ordering of the numbering does not necessarily correspond to the profile's temporal position in the trajectory.</td>
</tr>
</tbody>
</table>

##Variable Attributes##