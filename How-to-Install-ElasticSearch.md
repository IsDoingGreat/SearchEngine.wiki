1. First of all download .deb file of elastic search 6.3.2 ([Link to Download Page](https://www.elastic.co/downloads/elasticsearch))
2. `sudo dpkg -i elasticsearch-2.3.1.deb`
This results in Elasticsearch being installed in `/usr/share/elasticsearch/` with its configuration files placed in `/etc/elasticsearch` and its init script added in `/etc/init.d/elasticsearch`.

3. autostart elastic in startup `sudo systemctl enable elasticsearch.service` OR just start it with `sudo systemctl start elasticsearch.service`

4. load `http://localhost:9200` to test if it is running

5. (Optional-do not install in production server) Install Kibana (just like above. [download link](https://www.elastic.co/downloads/kibana))

A very very good video for learning ElasticSearch: [Link](https://www.elastic.co/webinars/getting-started-elasticsearch?elektra=rtp&storm=learn&iesrc=ctr)

[Link To Refrence](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04)