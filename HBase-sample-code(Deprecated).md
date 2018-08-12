```java
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.conf.ReconfigurationServlet;
import org.apache.hadoop.hbase.HBaseConfiguration;
import org.apache.hadoop.hbase.HTableDescriptor;
import org.apache.hadoop.hbase.client.*;
import org.apache.hadoop.hbase.protobuf.generated.MasterProtos;
import org.apache.hadoop.hbase.util.Bytes;
import org.apache.hadoop.yarn.webapp.hamlet.Hamlet;

import java.io.IOException;
import java.sql.SQLOutput;

public class HBaseConnector {
    public static void main(String[] args) throws IOException {

        Configuration config = HBaseConfiguration.create();
        HTable table = new HTable(config, "testHBaseTable");
        Put put = new Put(Bytes.toBytes("rowKey"));
        put.add(Bytes.toBytes("testColumnFamily"), Bytes.toBytes("columnName"), Bytes.toBytes("It's a test!"));
        table.put(put);

        Get get = new Get(Bytes.toBytes("rowKey"));
        Result result = table.get(get);
        byte[] value = result.getValue(Bytes.toBytes("testColumnFamily"), Bytes.toBytes("columnName"));
        String valueStr = Bytes.toString(value);
        System.out.println("Get: " + valueStr);

        Scan scan = new Scan();
        scan.addColumn(Bytes.toBytes("testColumnFamily"), Bytes.toBytes("columnName"));
        ResultScanner scanner = table.getScanner(scan);

        try {
            for (Result res = scanner.next(); res != null; res = scanner.next()) {
                System.out.println("found row: " + res);
            }
        }
        finally {
            scanner.close();
        }

    }
}
```