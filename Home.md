# OpenConext-statistics API

See the [README](https://github.com/OpenConext/OpenConext-statistics/) how to run the stats server locally.

The stats API is a read-only API on top of influxDB. The main endpoints are:
* [Logins by time](https://github.com/OpenConext/OpenConext-statistics/wiki/login_time_frame) frame `GET /api/stats/login_time_frame`
* [Logins by period](https://github.com/OpenConext/OpenConext-statistics/wiki/login_period) `GET /api/stats/login_period`

Miscellaneous endpoints:
* First login `GET /api/stats/first_login` : The first login in the base login measurement
* Last login `GET /api/stats/last_login` : The last login in the base login measurement
* Service Providers `GET /api/stats/service_providers` : All known current and historical Service Providers
* Identity Providers `GET /api/stats/identity_providers` : All known current and historical Identity Providers
* Health `GET /health` : Health indicator to be used in Load Balancing software.

