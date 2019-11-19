## HDF5 Format
Our package ```taxidata``` use hdf5 format for Input/Output.

HDF5 (a.k.a Hierachical Data Format version 5) is good for saving data with certain structure with fast I/O.

Here is brief description of hierachy of our data.

filename.hdf5
> Groups
>> Group : taxidata
>>> Group :  {'Fields'}

>> Group : Errors
>> Group : remain
>> Group : Trip(optional)
>>> Dataset : origins
>>> Dataset : destinations

>> Group : etc. (optional)

> Datasets
>> Dataset : TimeTable
>> Dataset : TripTable (optional)
>> Dataset : id_list

> attributes
>> Date
>> TotalNumber
>> Total Trip (optional)
