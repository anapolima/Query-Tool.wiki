# Select
The `select` method is called to select data in the database. It receives as a parameter an object containing the data to be selected and always return an object with the fields `data` and `error` . The method is asynchronous and its use must be done using async await or promises.

## Select parameters
The `select` method receives as a parameter an object with the following keys:

* `table`: string with the value of the name of the table on which the select will be made;
* `columns`: array containing the name of the columns to be selected;
* `where`(optional): object. Each key of the where object will be the name of the column that will compose the conditions of the where clause, this key that take the name of the column will be an object containing the following keys:
  - `operator`: string with the name of the operator that will be used. Accepted values: _=, !=,  <, >, <=. >=, is, is not, in, not in, like, ilike, not like, not ilike, between_ and _not between_;
  - `value`: integer, string, or array containing the value the operator references. Pass values as arrays only when making use of the in, between, not in and not between operators;
  - `percent`(optional): when making use of the operator `LIKE` and derivatives, the `percent` key can be included. It indicates where the wild card `%` will be. Accepts the values `start`, for `LIKE ‘%foo’`, `end` for `LIKE ‘foo%’` and `both` for `LIKE ‘%foo%’`. For `LIKE ‘foo’`, the `percent` key can be omitted. 
* `logicalOperators`(optional): array containing the logical operators of the where clause in the order they should be put according to the order of the columns in the where object. If where has only one column, logicalOperators is not needed.
* `join`(optional): object. Each key of this object will be the name of a table that will compose the join. This keys also store an object, in turn, containing the following keys:
  - `join`: stores a string with the join type to be performed on that table. Accepted values: _JOIN, INNER JOIN, LEFT JOIN, RIGHT JOIN_ and _FULL OUTER JOIN_, case insensitive.
  - `on`: stores an object whose keys are the name of a column of the new join table. This keys are also storing objects. The last ones will be objects containing the following keys:
    * `operator`: string with the name of the operator that will be used. Accepted values: _=, !=,  <, >, <=. >=, is, is not, in, not in, like, ilike, not like, not ilike, between_ and _not between_;
    * `value`: integer, string, or array containing the value the operator references. Pass values as arrays only when making use of the in, between, not in and not between operators;
    * `percent`(optional): when making use of the operator `LIKE` and derivatives, the `percent` key can be included. It indicates where the wild card `%` will be. Accepts the values `start`, for `LIKE ‘%foo’`, `end` for `LIKE ‘foo%’` and `both` for `LIKE ‘%foo%’`. For `LIKE ‘foo’`, the `percent` key can be omitted.
  - `logicalOperators`(optional): array containing the logical operators in the order they should be put according to the order of the columns in the `on` object. If `on` has only one column, logicalOperators is not needed.
* `groupBy`(optional): array containing the name of the columns by which the selection should be grouped;
* `orderBy`(optional): array containing the name of the columns by which the selection should be ordered;
* `having`(optional): object containing the following keys:
  - `columns`: stores an object whose keys will be the name of a column. This keys, in turn, will be objects containing the following keys:
    * `operator`: string with the name of the operator that will be used. Accepted values: _=, !=,  <, >, <=. >=, is, is not, in, not in, like, ilike, not like, not ilike, between_ and _not between_;
    * `value`: integer, string, or array containing the value the operator references. Pass values as arrays only when making use of the in, between, not in and not between operators;
    * `percent`(optional): when making use of the operator `LIKE` and derivatives, the `percent` key can be included. It indicates where the wild card `%` will be. Accepts the values `start`, for `LIKE ‘%foo’`, `end` for `LIKE ‘foo%’` and `both` for `LIKE ‘%foo%’`. For `LIKE ‘foo’`, the `percent` key can be omitted.
  - `logicalOperators`(optional): array containing the logical operators in the order they should be put according to the order of the columns in the `columns` object. If `columns` has only one column, logicalOperators is not needed.

### Structure
See a generic example of this structure:
```
{
    table: "table_name",
    columns: ["column1", "column2"],
    where: {
        coulumn_name: {
            operator: "operator",
            value: ["value"] || 1 || “value”,
            percent: “start" || “end" || “both",
        },
    },
    logicalOperators: ["AND"],
    join: {
        tableToJoin: {
            join: "join type",
            on: {
                tableToJoinColumn: {
                    operator: "operator",
                    value: ["value"] || 1 || “value”,
                    percent: “start" || “end" || “both",
                },
            },
            logicalOperators: [“OR"],
        }
    },
    groupBy: ["columnName", "columnName2"],
    orderBy: ["columnName", "columnName2"],
    having: {
        columns: {
            columnName: {
                operator: "operator",
                value: ["value"] || 1 || “value”,
                percent: “start" || “end" || "both"
            },
        },
        logicalOperators: [“AND"],
    }
}
```

### Practical example
Below is an example of using the `select` method:

Given the table `users`:

<img width="509" alt="Table users" src="https://user-images.githubusercontent.com/63270651/138144598-f3e9db39-b307-41b7-9304-fdf960730cd5.png">

We will make the select below:
```
const select = {
        table: "users",
        columns: ["*"],
        where: {
            id: {
                operator: ">=",
                value: 133
            }
        },
        logicalOperators: [],
        orderBy: [“id desc"],
    }

// async await
const selectResult = await query.select(select);

// promise
query.select(select)
    .then( (result) => res.send(result.data))
    .catch( (error) => res.send(error));
```

## Select return
The `select` method will always return an object with the following keys:
* `data`: array containing the selection result, if the selection fails, data will be false;
* `error`: object containing the transaction and passing parameters errors occurred during transaction.

See below the return of the `select` mede earlier:
```
{
  error: {
    transaction: false,
    params: false
  },
  data: [
       { id: 135, name: 'Elisa', age: 28 },
       { id: 134, name: 'Ana', age: 20 },
       { id: 133, name: 'Thalles', age: 24 }
 ]
}
```