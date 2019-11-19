## HDF5 Format
Our package ```taxidata``` use hdf5 format for Input/Output.

HDF5 (a.k.a Hierachical Data Format version 5) is good for saving data with certain structure with fast I/O.

Here is brief description of hierachy of our data.

**Filename.hdf5**
> ***Groups***
>> Group : **taxidata**
>> - Group for taxi.
>>> Dataset :  {'Fields'}
>>> - 'field' can be anything (i.e. latitude, longitude, time etc.) but all data must have same length.
>>>> ***attributes***
>>>>> None sign : (sign of None)
>>
>> Group : **Errors**
>> - Group for data which processor classify as error.
>>
>> Group : **remain**
>> - Group for data which the time of data is out of date.
>>
>> Group : **Trip** *(optional)*
>> - Group for trip data which is consist of two point of taxi data points.
>>> Dataset : **origins**
>>>  - prior data points consist of trip
>>>
>>> Dataset : **destinations**
>>>  - latter data points consist of trip
>>
>> Group : etc. *(optional)*
>
> ***Datasets***
>> Dataset : **TimeTable**
>> - 2d array saving index of data with axes (time. id_index).
>>
>> Dataset : **id_list**
>> - id index for TimeTable.
>
> ***attributes***
>> **Date**
>> - Date of current data.
>>
>> **TotalNumber**
>> - Total taxi number of current data.
>>
>> **TotalTrip** *(optional)*
>> - Total trip number of current data.
>>
>> **Processor** *(optional)*
>> - The processor which do preprocessing.
