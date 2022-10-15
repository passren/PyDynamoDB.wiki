In boto3, _**batch_execute_statement**_ is the way to run statements with batch. Please refer to boto3 API: [DynamoDB.Client.batch_execute_statement](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html#DynamoDB.Client.batch_execute_statement)

With PyDynamoDB, there are two ways to run statements with batch model.

### cursor.executemany
```Python
sql = """
    INSERT INTO table VALUE {
        'key_partition': ?, 'key_sort': ?, 
        'col': ?, ...
    }
"""
params = [
    ["test_many_rows_1", 0, ...],
    ["test_many_rows_1", 1, ...],
    ["test_many_rows_1", 2, ...],
    ...
]
cursor.executemany(sql_many_rows_, params_)
```

### connection.autocommit = False
Once setting autocommit to True, it will trigger run statements with batch model.
You can't have both read(SELECT) and write(INSERT/UPDATE/DELETE) statements between False and True switch.
DDL operations are not supported for batch model also.
```Python
with connect() as conn:
    cursor = conn.cursor()
    conn.autocommit = False
    cursor.execute("INSERT INTO ...", [param, ...])
    cursor.execute("INSERT INTO ...", [param, ...])
    ...
    conn.autocommit = True
```