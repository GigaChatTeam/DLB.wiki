### Some important things
* All points are safe for JSON (when choosing JSON serialization format)
* In the GET parameters, you can specify format of data serialization. JSON, XML, or YAML. By default, JSON is selected.
* `TIMESTAMP` format - string in form `YYYY-mm-dd hh:MM:SS.sss`
* As separator for arguments with type array, use symbol `-`

### Authorization of requests
In POST or GET fields, keys `id` - `INT64` (ID of user who is going to make download) and `token` - `STRING` (time token with corresponding requested intentions) must be specified

# Points of operations with accounts

| Path                                     | Description                                                                     | Parameters                   | Current version and last applied commit |
|------------------------------------------|---------------------------------------------------------------------------------|------------------------------|:---------------------------------------:|
| <?>/accounts/<`INT64`:user>              | Return all available data for requesting user.                                  | `user`: ID of requested user |           **Not implemented**           |
| <?>/accounts/<`INT64`:user>/profile      | Return maximum available data about profile of requested user                   | `user`: ID of requested user |           **Not implemented**           |
| <?>/accounts/<`INT64`:user>/coincidences | Return all available data about intersections of requested and requesting users | `user`: ID of requested user |           **Not implemented**           |

# Points of operations with channels
| Path                                               | Description                                                                                                          | Parameters                                                                                                                                                                                                        | Current version and last applied commit |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------:|
| <?>/history/channels                               | Returns all channels in which user participates                                                                      | `channel`: ID of requested channel                                                                                                                                                                                |           **Not implemented**           |
| <?>/history/channels/<`INT64`:channel>/messages    | Return up to 50 messages according to specified parameters from requested channel                                    | `channel`: ID of requested channel<br>`start` - `TIMESTAMP`: time at which messages scanning starts<br>`end` - `TIMESTAMP`: time at which messages scanning ends<br>`limit` - `INT8`: count of requested messages |           **Not implemented**           |
| <?>/history/channels/<`INT64`:channel>/users       | Returns up to 20 users in specified channel. Preference will be given to administrators, last and most active users. | `channel`: ID of requested channel<br>`order` - `STRING[]`: filtering order for selection<br>`start` - `INT64`: which index to start sampling from after sorting<br>`limit` - `INT8`: count of requested users    |           **Not implemented**           |
| <?>/history/channels/<`INT64`:channel>/permissions | Returns statuses of all permissions of requesting user in specified channel                                          | `channel`: ID of requested channel                                                                                                                                                                                |           **Not implemented**           |