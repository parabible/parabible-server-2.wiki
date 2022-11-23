Endpoint: /api/v2/health

There are no parameters. The point is just to check system health (which roughly corresponds to access to the server).

Example: [/api/v2/health](https://dev.parabible.com/api/v2/health)

## Returns

Returns 200 `OK` when the server can access the database. Otherwise, should return some sort of error (TODO: document errors).