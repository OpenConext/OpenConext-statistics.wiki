The `login_period` endpoint returns the number of total logins from the specified period. It supports the following query parameters:

**period** : The `period` in the `\d{4}[YQMWD]{0,1}\d{0,3}$` format which determines the period for which logins are aggregated. Examples: `2018`, `2018M1`, `2018Q3`, `2018W52`, `2018D158`

**idp_entity_id** : The optional IdP entity-id to filter the results.

**sp_entity_id** : The optional SP entity-id to filter the results.

**include_unique** : The optional `true` / `false` indicator with the default of `true` which specifies if the count for unique logins is included in the result.

**group_by** : The optional comma-separated tags which determines how the results are grouped together. Valid values are the tag names of the `idp_entity_id` and `sp_entity_id` information in the main logins measurement.

Example:
```
curl -u dashboard:secret "http://localhost:8080/api/stats/login_time_frame?from=2017-01-01&to=2018-01-01&scale=month&idp_entity_id=https://identity-provider/0GFBFHU8FPFG4QW&group_by=sp_entity_id"
```
It will return per SP all the aggregated non-unique and unique logins per month for the IdP `https://identity-provider/0GFBFHU8FPFG4QW`. The number of results - given that every month at least one login has taken place for each SP - is the number of SP's * 12 months * 2. Shortened result:
```
[
  {
    "count_user_id": 250,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/0MY3BH19W77JMK3",
    "time": "2017M1"
  },
....
  {
    "distinct_count_user_id": 269,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/ZOOL5OIJBRAN6QG",
    "time": "2017M12"
  }
]
```
