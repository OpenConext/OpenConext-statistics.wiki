The `login_aggregated` endpoint returns the number of total aggregated logins from the specified period. It supports the following query parameters:

**period** : The optional `period` in the `\d{4}[QMWD]{0,1}\d{0,3}$` format which determines the period for which logins are aggregated. Examples: `2018`, `2018M1`, `2018Q3`, `2018W52`, `2018D158`

**from** : The optional `from` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.

**to** : The optional `to` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.

**idp_id** : The optional IdP entity-id - name of the tag of the unique IdP id - to filter the results.

**sp_id** : The optional SP entity-id - name of the tag of the unique SP id -to filter the results.

**include_unique** : The optional `true` / `false` indicator with the default of `true` which specifies if the count for unique logins is included in the result.

**group_by** : The optional comma-separated tags which determines how the results are grouped together. Valid values are the tag names of the `idp_id` and `sp_entity_id` information in the main logins measurement.

**epoch** : The optional epoch parameter that determines the time format in the response. By default the API returns timestamps in RFC3339 format with nanosecond precision. For milliseconds use `ms`.

**state** : The optional status of the Provider. By default all the statuses are returned. Valid values are the default `all`, ``prodaccepted` and `testaccepted`

Note that either the `period` or the combination `from` and `to` must be specified. 

Example:
```
curl --user dashboard:secret "http://localhost:8080/api/stats/login_aggregated?period=2017&idp_id=https://identity-provider/0GFBFHU8FPFG4QW"
```
It will return the total of logins for the IdP `https://identity-provider/0GFBFHU8FPFG4QW` in the year 2017. 
```
[
  {
    "sum_count_user_id": 149309,
    "time": "2017"
  },
  {
    "sum_distinct_count_user_id": 151698,
    "time": "2017"
  }
]
```
When you use the `group_by` parameter the results are grouped by either IdP, SP or both - the latter will produce a lot of JSON.
```
curl --user dashboard:secret "http://localhost:8080/api/stats/login_aggregated?period=2017M1&idp_id=https://identity-provider/0GFBFHU8FPFG4QW&group_by=sp_entity_id" | jq .
```
And the - shortened - results:
```
[
  {
    "sp_entity_id": "https://service-provider/0MY3BH19W77JMK3",
    "sum_count_user_id": 250,
    "time": "2017M1"
  },
  {
    "sp_entity_id": "https://service-provider/ZOOL5OIJBRAN6QG",
    "sum_distinct_count_user_id": 250,
    "time": "2017M1"
  }
]
```
The last example returns all the logins per SP and IdP for the year 2018 - thus effectively the entire 2018 login matrix:
```
curl --user dashboard:secret "http://localhost:8080/api/stats/login_aggregated?period=2018&group_by=sp_entity_id,idp_id"
```