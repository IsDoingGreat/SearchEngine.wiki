After installing HBase, run the HBase via: `bin/start-hbase.sh`. Then open the shell `bin/hbase shell`.
1. Creating a table: `create 'tableName', 'columnFamily'` warn that every table should have at least a columnFamily so we define it at first.
2. List information about your table: `list 'tableName'`
3. Use `describe` command to see details, including configuration defaults: `describe 'tableName'`
4. To put data into your table, use the `put` command. `put 'tableName', 'rowKey', 'columnFamily:columnQualifier', 'value'`
5. One of the ways to get data from HBase is to scan. Use the `scan` command to scan the table for data. You can limit your scan, but for now, all data is fetched. `scan 'tableName'`
6. To get a single row of data at a time, use the `get` command.`get 'tableName', 'rowKey'`
7. If you want to delete a table or change its settings, as well as in some other situations, you need to disable the table first, using the `disable` command. You can re-enable it using the `enable` command. `disable 'tableName'`  `enable 'tableName'`
8. To drop a table first disable it then use `drop` command. `drop 'tableName'`
9. To exit the HBase Shell and disconnect from your cluster, use the `quit` command. HBase is still running in the background.
