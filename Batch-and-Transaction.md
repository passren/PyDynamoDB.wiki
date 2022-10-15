In boto3, _**batch_execute_statement**_ is the way to run statements with batch. Please refer to boto3 API: [DynamoDB.Client.batch_execute_statement](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dynamodb.html#DynamoDB.Client.batch_execute_statement)

With PyDynamoDB, there are two ways to run statements in batch model.

### cursor.executemany
```Python
sql = """
    INSERT INTO table VALUE {
        'key_partition': ?, 'key_sort': ?, 
        'col_str': ?,'col_num': ?, 'col_byte': ?
    }
"""
params = [
    ["test_many_rows_1", 0, "test case many 0", "0", b"0"],
    ["test_many_rows_1", 1, "test case many 1", "1", b"1"],
    ["test_many_rows_1", 2, "test case many 2", "2", b"2"],
    ["test_many_rows_1", 3, "test case many 3", "3", b"3"],
    ["test_many_rows_1", 4, "test case many 4", "4", b"4"],
    ["test_many_rows_1", 5, "test case many 5", "5", b"5"],
    ["test_many_rows_1", 6, "test case many 6", "6", b"6"],
]
cursor.executemany(sql_many_rows_, params_)
```

### connection.autocommit = False
