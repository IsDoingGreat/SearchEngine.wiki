After installation of Elasticsearch on your pc,

Open the Elasticsearch configuration file for editing (in terminal):

write command : `sudo nano /etc/elasticsearch/elasticsearch.yml`

in this file, find the `network.host` parameter and uncomment this line and set it to your system IP (you can find it with command `ifconfig` in terminal)

In next part you must uncomment `cluster.name` parameter and set it to any name like "isDoingGreat".

After that uncomment `node.name` and set it to any name like "node-1".

Then uncomment `discovery.zen.ping.unicast.hosts: ["ip1",...]` and write other computer's in cluster IPs in this format (["ip1",...])

After all you can set master nodes in cluster. For this goal write this command in the file:

`node.master: true`

In addition you can set your node to have permission to store data use this command:

`node.data: true`

In last part, restart your Elasticsearch using this command:

`sudo systemctl restart elasticsearch.services`

Done! 👍 