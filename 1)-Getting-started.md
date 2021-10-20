# Instantiating

To instantiate the `QueryTool`, you can execute the code below:
```
// require
const QueryTool = require("query-tool");
const query = new QueryTool();

// import
import QueryTool from "query-tool";
const query = new QueryTool();
```

# Settings
To use the `QueryTool`, you must specify how to connect to the database. To do that, you need to send to the `Config` method an object containing the informations about the connection to be established. The only required field is the `method`, that must have the value client, in case of a client connection, or pool, in case of a pooled connection.


## Setting up a Client connection
See the example below:
```
const config = {
    method: "client",
    host: "my.database-server.com",
    port: 3324,
    database: "database-name",
    user: "database-user",
    password: "secretpassword!!"
}

query.Config(config);
```
For more configuration options, check [this link](https://node-postgres.com/api/client). All options available in it are also valid on QueryTool.

## Setting up a Pool connection
See the example below:
```
const config = {
    method: "pool",
    host: "my.database-server.com",
    port: 3324,
    database: "database-name",
    user: "database-user",
    password: "secretpassword!!",
    max: 20,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 2000,
}

query.Config(config);
```
For more configuration options, check [this link](https://node-postgres.com/api/pool). All options available in it are also valid on QueryTool. 

# Starting the connection
To start the connection just call the `StartConnection()` method. It will be responsible to make the connection as specified during setup.
The call to this method will return an object with the `success` and `error` keys. If the connection is successfully started, `success` will be true, and `error` will be false. Otherwise, `success` will be false and `error` will have the error connection message.

```
const connection = await query.StartConnection();

{
   success: true,
   error: false
}
```

With the connection properly started, now it is possible to use the other methods of `QueryTool`.
