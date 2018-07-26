1. Download the hadoop file with: `wget http://apache.mirrors.tds.net/hadoop/common/hadoop-3.0.3/hadoop-3.0.3.tar.gz`
2. Run this command on terminal `wget https://dist.apache.org/repos/dist/release/hadoop/common/hadoop-3.0.3/hadoop-3.0.3.tar.gz.mds`
3. For checking that you have downloaded the true file run this command `shasum -a 256 hadoop-3.0.3.tar.gz` and then compare the result with SHA-256 value in the .mds file with: `cat hadoop-3.0.3.tar.gz.mds`
4. So if everything is true and you have downloaded the true file then run: `tar -xzvf hadoop-3.0.3.tar.gz`
5. If you want to install the software locally move the file /usr/local: `sudo mv hadoop-3.0.3 /usr/local/hadoop`
6. Hadoop requires that you set the path to Java, either as an environment variable or in the Hadoop configuration file. First open hadoop-env.sh: `sudo nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh` and then add this to the file: `#export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")`
7. Now you can run hadoop: `/usr/local/hadoop/bin/hadoop`
8. now we can run a MapReduce program with hadoop. For so creat a directory via `mkdir ~/input` and then copy Hadoop's configuration files into it to use those files as our data `cp /usr/local/hadoop/etc/hadoop/*.xml ~/input`.
And now we can run MapReduce via `/usr/local/hadoop/bin/hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.0.3.jar grep ~/input ~/grep_example 'principal[.]*'
`
 
For more information you can see: https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-16-04