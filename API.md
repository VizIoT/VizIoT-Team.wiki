# API Documentation

Contains all API documentation for the backend.

Each section starts with a list of related APIs and descriptions, followed by sub-sections describing each end point.

## Devices
|Path|Description|
|---|---|
|`GET` `api/networks/:networkId/devices`|Get a list of device information for a given network|

#### `GET` `api/network/:networkId/devices`

Response Body:
```
{
  "devices": [
     {
        "uuid": PropTypes.string.isRequired,
        "alias": PropTypes.string,
        "socketAddr": PropTypes.string.isRequired,
        "ip": PropTypes.string.isRequired,
        "port": PropTypes.string.isRequired,,
        "macAddr": PropTypes.string.isRequired,
        "lastSeen": PropTypes.string.isRequired,
    },
    ...
  ]
}
```

## Data Analysis
|Path|Description|
|---|---|
|`POST` `api/networks/:networkId/data/aggregate`|Compute a list of aggregated data based on a configuration|

#### `POST` `api/networks/:networkId/data/aggregate`

Request Body:
```
{
  forDevice: 'a-mac-address' or 'all_combined', not required, default is 'all_combined'
  aggregateValue: Int
  aggregateUnit: one of 'SECOND', 'MINUTE', 'HOUR', 'DAY'
  aggregateProp: [
    properties to aggregate...
    a property is one of 'ACTIVITY_COUNT', 'COUNT_3RD', 'COUNT_NON_3RD'... TBD
  ],
  startTS: 'defines start of data range',
  endTS: 'defines end of data range, or until present time if no specified', not required
}
```

