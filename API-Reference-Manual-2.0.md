# Service Selection APIs
These are the functions that can be used to select services for tuning.

## 1. APISelAVService

#### Description
This function selects a service specified by its service reference.

#### Prototype
`STATUS APISelAVService(SERV_REF service)`

#### Parameters
|**Parameter** |**Type** |**Direction** |**Description**
---|---|---|---
|`service`|`SERV_REF`|Input|The service to be selected

#### Parameter Restrictions
None

#### Actions
Selects the service specified by the `service` parameter. It selects the video, audio, data and subtitle components if they are available and returns with `STATUS` of `OK`.
If the service is not selected successfully, the function returns with `STATUS` of `NOT_OK`.

#### Returned `STATUS` Values   

`OK`
`NOT_OK`

#### Called By : 
Application layer

#### Resides In : 
Core layer

#### Comments: 
None

## 2. APISelFavService

#### Description
This function selects a service specified by a favorite channel number.

#### Prototype
`STATUS APISelFavService(UBYTE fav_channel_number, SERV_REF *service)`

#### Parameters
|**Parameter** |**Type** |**Direction** |**Description**
---|---|---|---
|`fav_channel_number`|`UBYTE `|Input|Number of the favorite channel to be selected
|`service`|`SERV_REF *`|Output|Pointer to service reference data

#### Parameter Restrictions
|**Parameter** |**Allowed Values** 
---|---
|`fav_channel_number`|>=0 and < number of favorite channels for which memory was reserved during initialization

#### Actions
Selects the service assigned to the favorite channel number specified by the `fav_channel_number` parameter (selecting the video, audio, data and subtitle components if they are available), stores the service reference for the service in the `SERV_REF` structure pointed to by the `service` parameter and returns with `STATUS` of `OK`.   
If the specified favorite channel number is invalid, the function returns with a `STATUS` of `NUMER_OUT_OF_RANGE`.   
If the service reference data for the specified favorite channel number cannot be retrieved (from the NVRAM), the function returns with a `STATUS` of `NO_SERVICE_DATA`.   
If the service is not selected successfully, the function returns with `STATUS` of `NOT_OK`.

#### Returned `STATUS` Values
`OK`
`NOT_OK`
`NUMER_OUT_OF_RANGE`
`NO_SERVICE_DATA`

#### Called By : 
Application layer

#### Resides In : 
Core layer

#### Comments: 
None

