> [Wiki](https://github.com/kerfoot/ioosngdac/wiki) ▸ **Glider Background and Sampling Terminology**

This page describes the main glider types as well as the terminology used throughout the rest of the wiki.

##Contents##

+ [Glider Types](#glider-types)
+ [Sampling Pattern Terminology](#sampling-pattern-terminology)

##Glider Types##
As of this writing, there are 3 major buoyancy driven glider types that are currently utilized by IOOS Regional Associations:
+ Seaglider
+ Spray
+ Slocum

##Sampling Pattern Terminology##

The schematic and definitions below illustrate the sampling characteristics of a profiling glider.  This vocabulary will be used in the glider files to enable easy access to one or more of these features from a glider deployment:

![Glider Sampling Patterns and Terms](https://raw.githubusercontent.com/kerfoot/ioosngdac/master/doco/glider-sampling-patterns.png)

+ __Profile__: A single vertically oriented track of a glider, either upward or downward through the water column.  A profile is one-half of a <strong>dive</strong>.  The profile is the fundamental atomic data type used by the __NGDAC__.  All data submitted to the __NGDAC__ is submitted as individual profiles, containing the various water column properties or sensor values.  Full descriptions of the [NetCDF]() file format description can be found as [CDL](), [NetCDF file]() and [NCML]() can be found [here]().
+ __Dive__: A single vertical <strong>profile</strong> to depth followed by a vertical <strong>profile</strong> towards the surface.  A dive does not necessarily begin with or terminate with a surfacing and/or gps fix.
+ __Segment__: The set of data collected between 2 gps fixes obtained while the glider is on the surface of the water.  The first gps fix is acquired prior to the beginning of a dive and the second gps fix is acquired following the completion of at least one dive.  Glider <strong>segments</strong> always consist of at least one, and possibly many <strong>dives</strong>.
+ __Trajectory or Deployment__: A series of one or more <strong>segments</strong> completed by a glider between the time of deployment and the time of recovery.  