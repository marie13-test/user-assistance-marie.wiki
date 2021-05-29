# Service Selection APIs
This section explains the usage of the service selection APIs

## 1. Service Selection by Service Reference
This function selects a service by its service reference:   


`STATUS APISelAVService(SERV_REF service)`    


The service to be selected is specified by the `service` parameter. The `SERV_REF` structure used is defined as follows:    

```
typedef struct    
{    
   USHORT service_id;
   USHORT transport_stream_id;
   USHORT original_network_id;    
} SERV_REF;
```

The `service_id` element contains  the service identifier, the `transport_stream_id` element contains the transport stream identifier and the `original_network_id` element contains the original network identifier for the service. The values for these elements are normally derived from the data returned by DVBSI enquiry functions.   
The function selects the service specified by the `service` parameter (selecting the video, audio, data and subtitle components if they are available) and returns with `STATUS` of `OK`.   
If the service is not selected successfully, the function returns with `STATUS` of `NOT_OK`.

## 1. Service Selection by Favorite Channel Number
This function selects a service by a favorite channel number.   


`STATUS APISelFavService(UBYTE fav_channel_number, SERV_REF *service)`

The number of the favorite channel to be selected is specified by the `fav_channel_number` parameter. The favorite channel number must be greater than or equal to 0 and less than the number of favorite channels for which memory was reserved during initialization using the `InitFavChannels` function.   
The function selects the service assigned to the specified favorite channel (selecting the video, audio, data and subtitle components if they are available), stores the service reference for the service in the `SERV_REF` structure pointed to by the `service` parameter and returns with `STATUS` of `OK`. The `SERV_REF` structure is described in [section1]().   
If the specified favorite channel number is invalid, the function returns with a `STATUS` of `NUMER_OUT_OF_RANGE`.   
If the service reference data for the specified favorite channel number cannot be retrieved (from the NVRAM), the function returns with a `STATUS` of `NO_SERVICE_DATA`.   
If the service is not selected successfully, the function returns with `STATUS` of `NOT_OK`.

