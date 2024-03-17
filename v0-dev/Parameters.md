# Types

| Type name | Type JSON-parent | Range of values                                 | Description                                            | Notes                                                                                                                                        |
|:---------:|:----------------:|:------------------------------------------------|:-------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| TIMESTAMP |     NUMERIC      | `-251508931200` -> `316516204799.999999`        | Count of seconds from UNIX-epoch                       | Specify a point and values after it not necessary<br/>Date values from `01 Jan -6000 00:00:00.000000` to `Fri, 31 Dec 11999 23:59:59.999999` |
|   INT64   |     NUMERIC      | `-9223372036854775808` -> `9223372036854775807` | Number                                                 |                                                                                                                                              |
|   INT16   |     NUMERIC      | `-32768` -> `32767`                             | Number                                                 |                                                                                                                                              |
|  STRING   |      STRING      | <center>-<center/>                              | String                                                 |                                                                                                                                              |
|  \<T\>[]  |  ARRAY OF \<T\>  | <center>-<center/>                              | Array of elements of type T, separated with `&` symbol |                                                                                                                                              |

