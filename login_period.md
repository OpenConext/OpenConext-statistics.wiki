The `login_period` endpoint returns the number of total logins from the specified period. It supports the following query parameters:

**period** : The `period` in the `\d{4}[YQMWD]{0,1}\d{0,3}$` format which determines the period for which logins are aggregated. Examples: `2018`, `2018M1`, `2018Q3`, `2018W52`, `2018D158`

**idp_entity_id** : The optional IdP entity-id to filter the results.

**sp_entity_id** : The optional SP entity-id to filter the results.

**include_unique** : The optional `true` / `false` indicator with the default of `true` which specifies if the count for unique logins is included in the result.

**group_by** : The optional comma-separated tags which determines how the results are grouped together. Valid values are the tag names of the `idp_entity_id` and `sp_entity_id` information in the main logins measurement.

Example:
```
curl --user dashboard:secret "http://localhost:8080/api/stats/login_period?period=2017&idp_entity_id=https://identity-provider/0GFBFHU8FPFG4QW"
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
When you use the `group_by` parameter the results are grouped by either IdP, SP or both - the latter will produce very much JSON.
```
curl --user dashboard:secret "http://localhost:8080/api/stats/login_period?period=2017M1&idp_entity_id=https://identity-provider/0GFBFHU8FPFG4QW&group_by=sp_entity_id" | jq .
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
curl --user dashboard:secret "http://localhost:8080/api/stats/login_period?period=2018&group_by=sp_entity_id,idp_entity_id"
```