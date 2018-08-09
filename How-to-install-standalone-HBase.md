1. Download the binary file from http://www-eu.apache.org/dist/hbase/1.2.6.1/
2. Extract the file via `tar xzvf hbase-1.2.6.1-bin.tar.gz`  
3. Set the JAVA_HOME in _conf/hbase-env.sh_
4. Create a directory like **testuser** under _/home_ 
5. Then Edit _conf/hbase-site.xml_ like this:
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/testuser/hbase</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/testuser/zookeeper</value>
  </property>
  <property>
    <name>hbase.unsafe.stream.capability.enforce</name>
    <value>false</value>
    <description>
      Controls whether HBase will check for stream capabilities (hflush/hsync).

      Disable this if you intend to run on LocalFileSystem, denoted by a rootdir
      with the 'file://' scheme, but be mindful of the NOTE below.

      WARNING: Setting this to false blinds you to potential data loss and
      inconsistent system state in the event of process and/or node failures. If
      HBase is complaining of an inability to use hsync or hflush it's most
      likely not a false positive.
    </description>
  </property>
</configuration>
```
Warn that you do not need to create the HBase data directory. HBase will do this for you.

6. Now it's done and you can run it via: `bin/start-hbase.sh`
7. For stoping the HBase use `./bin/stop-hbase.sh` command
7. To see the HBase Web UI use http://localhost:16010
8. For running HBase shell: `./bin/hbase shell`

Recource: https://hbase.apache.org/book.html#quickstart