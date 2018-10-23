The `unique_login_count` endpoint returns the number of unique logins in between the specified `from` and `to`. It supports the following query parameters:

**from** : The required `from` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.

**to** : The required `to` date either in UTC epoch-seconds or in the `YYYY-MM-dd` format.

**idp_id** : The required IdP entity-id - name of the tag of the unique IdP id - to filter the results.

**sp_id** : The required SP entity-id - name of the tag of the unique SP id -to filter the results.

**epoch** : The optional epoch parameter that determines the time format in the response. By default the API returns timestamps in RFC3339 format with nanosecond precision. For milliseconds use `ms`.

**state** : The optional status of the Provider. By default all the statuses are returned. Valid values are the default `all`, ``prodaccepted` and `testaccepted`

Note that the `idp_id` and `sp_id` are required for this endpoint.

Example:
```
curl --user dashboard:secret "http://localhost:8080/api/stats/public/unique_login_count?from=1445589227&to=1540271143&idp_id=https://idp/1&sp_id=https://sp/1" | jq .
```
It will return the total of logins for the specified IdP and SP. 
```
[
  {
    "count_user_id": 2,
    "distinct_count_user_id": 2,
    "time": "2015-10-23T08:33:47Z"
  }
]
```
