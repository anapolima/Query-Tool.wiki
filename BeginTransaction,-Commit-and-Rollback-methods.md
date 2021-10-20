# BeginTransaction, Commit and Rollback

The `BeginTransaction` method must be used when making insertions, updates or deletes in more than one table.
`BeginTransaction` is only effective if `Insert`, `Update` and `Delete` called after `BeginTransaction` have their own `beginTransaction` false.

 The `Commit` method should be used to commit the changes made by the `Insert`, `Update` or `Delete` methods, while `Rollback` should be used to revert the changes if an error occurs.

The three methods return an object with the following keys:
* `success`: stores a boolean, true if commit, rollback or begin transaction was performed successfully, or false in case of error;
* `error`: stores the error message obtained during commit, rollback or begin transaction, stores false if the commit, rollback or begin transaction was executed successfully.

### Practical example
```
const connection = await query.StartConnection();

    if (connection.success)
    {
        query.BeginTransaction()

        const tableUsers = {
            beginTransaction: false,
            table: "users",
            columns: {
                age: {
                    value: "25",
                    type: "integer",
                },
            },
            where: {
                id: {
                    operator: "=",
                    value: 132,
                }
            },
            logicalOperators: [],
            returning: ["*"],
        }
        const updateTableUsers = await query.Update(tableUsers);

        const tableClients = {
            beginTransaction: false,
            table: "clients",
            columns: {
                client_age: {
                    value: "32",
                    type: "integer",
                },
                client_name: {
                    value: "Danielle",
                    type: "string",
                }
            },
            where: {
                id: {
                    operator: "=",
                    value: 2,
                }
            },
            logicalOperators: [],
            returning: ["*"],
        }
        const updateTableClients = await query.Update(tableClients);
    
        if (Array.isArray(updateTableUsers.data) && Array.isArray(updateTableClients.data))
        {
            console.table(updateTableUsers.data);
            console.table(updateTableClients.data);
            
            const commit = await query.Commit();
            
            if (commit.success)
            {
                console.log("commit successfully");
                query.EndPool();
            }
            else
            {
                console.log(commit.error);
            }
        }
        else
        {
            const rollback = await query.Rollback();
            if (rollback.success)
            {
                console.log("rollback successfully");
                query.EndPool();
            }
            else
            {
                console.log(rollback.error);
            }
        }
    }
    else
    {
        console.log(connection);
    }
```

Is highly recommended that after using the `BeginTransaction` method there is always a `Commit` or `Rollback`.
To make inserts, updates and deletes with begin transaction in only one table is recommended to use the `beginTransaction` of the method itself.