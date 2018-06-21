# OpenConext-statistics API

See the [README](https://github.com/OpenConext/OpenConext-statistics/) how to run the stats server locally.

The stats API is readonly and is a thin layer on top of influxDB. The main endpoints are:
* Logins by time frame `GET /api/stats/login_time_frame`
* Logins total by period `GET /api/stats/login_period`
The `login_time_frame` endpoint returns all logins from the specified from-time and optional end-time. It supports the following query parameters:
**from** : The `from` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.
**to** : The optional `to` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.
**scale** : The optional time scale of the logins, defaults to `day`. Valid values are `minute`, `hour`, `day`, `week`, `month`, `quarter` and `year` and the `scale` sums all logins within the same time scale together.
**idp_entity_id** : The optional IdP entity-id to filter the results.
**sp_entity_id** : The optional SP entity-id to filter the results.
**include_unique** : The optional `true` / `false` indicator with the default of `true` which specifies if the count for unique logins is included in the result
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
  {
    "count_user_id": 230,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/0MY3BH19W77JMK3",
    "time": "2017M2"
  },
  {
    "count_user_id": 277,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/0MY3BH19W77JMK3",
    "time": "2017M3"
  },
....
{
    "distinct_count_user_id": 294,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/ZOOL5OIJBRAN6QG",
    "time": "2017M10"
  },
  {
    "distinct_count_user_id": 276,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/ZOOL5OIJBRAN6QG",
    "time": "2017M11"
  },
  {
    "distinct_count_user_id": 269,
    "idp_entity_id": "https://identity-provider/0GFBFHU8FPFG4QW",
    "sp_entity_id": "https://service-provider/ZOOL5OIJBRAN6QG",
    "time": "2017M12"
  }
]
```

 
