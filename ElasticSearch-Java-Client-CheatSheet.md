add following dependency to your maven:
```xml
<dependency>
    <groupId>org.elasticsearch.client</groupId>
    <artifactId>elasticsearch-rest-high-level-client</artifactId>
    <version>${elastic.version}</version> <!-- 6.3.2 -->
</dependency>
```


And Then this is a Cheat Sheet:
```java
package testElastic;

import org.apache.http.HttpHost;
import org.elasticsearch.ElasticsearchException;
import org.elasticsearch.action.delete.DeleteRequest;
import org.elasticsearch.action.delete.DeleteResponse;
import org.elasticsearch.action.get.GetRequest;
import org.elasticsearch.action.get.GetResponse;
import org.elasticsearch.action.index.IndexRequest;
import org.elasticsearch.action.support.replication.ReplicationResponse;
import org.elasticsearch.client.RestClient;
import org.elasticsearch.client.RestHighLevelClient;
import org.elasticsearch.rest.RestStatus;

import java.io.IOException;
import java.util.Date;
import java.util.Map;

/**
 * Hello world!
 */
public class App {
    public static void main(String[] args) {

//https://www.elastic.co/guide/en/elasticsearch/client/java-api/current/java-admin.html

//https://www.elastic.co/guide/en/elasticsearch/client/java-rest/6.3/java-rest-high.html

//Create Java Elastic Client (client is thread-safe)
        RestHighLevelClient client = new RestHighLevelClient(
                RestClient.builder(
                        new HttpHost("localhost", 9200, "http")));


//Create Index Request
        IndexRequest indexRequest = new IndexRequest("posts", "_doc", "1")
                .source("user", "kimchy",
                        "postDate", new Date(),
                        "message", "trying out Elasticsearch");

//Run Index Query Sync   //client.indexAsync for Async
        try {
            client.index(indexRequest);
        } catch (Exception e) {
            e.printStackTrace();
        }


        GetRequest getRequest = new GetRequest(
                "posts",
                "_doc",
                "1");

        GetResponse getResponse;
        try {
            getResponse = client.get(getRequest);
            String index = getResponse.getIndex();
            String type = getResponse.getType();
            String id = getResponse.getId();
            if (getResponse.isExists()) {
                long version = getResponse.getVersion();
                String sourceAsString = getResponse.getSourceAsString();
                System.out.println(sourceAsString);
                Map<String, Object> sourceAsMap = getResponse.getSourceAsMap();
                System.out.println(sourceAsMap);
                byte[] sourceAsBytes = getResponse.getSourceAsBytes();
            } else {
                System.out.println("not found");
                //Not Exist ID
            }
        } catch (IOException e) {
            e.printStackTrace();
        } catch (ElasticsearchException e) {
            e.printStackTrace();
            if (e.status() == RestStatus.NOT_FOUND) {
                //Index Not Found
            }
        }

        DeleteRequest request = new DeleteRequest(
                "posts",
                "_doc",
                "1");

        try {
            DeleteResponse deleteResponse = client.delete(request);
            String index = deleteResponse.getIndex();
            String type = deleteResponse.getType();
            String id = deleteResponse.getId();
            long version = deleteResponse.getVersion();
            System.out.println(deleteResponse);
            ReplicationResponse.ShardInfo shardInfo = deleteResponse.getShardInfo();
            if (shardInfo.getTotal() != shardInfo.getSuccessful()) {

            }
            if (shardInfo.getFailed() > 0) {
                for (ReplicationResponse.ShardInfo.Failure failure : shardInfo.getFailures()) {
                    String reason = failure.reason();
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }

        try {
            //This line is a must. because Elastic Threads Are Not Daemon and If not close it. your program will not be closed.
            client.close();
        } catch (IOException e) {
            e.printStackTrace();
        }

    }
}

```