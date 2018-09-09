## ElasticSearch/Kibana Install

Install ElasticSearch and Kibana on a server as normal. The ElasticSearch instances must be accessible to HoneyPoke servers. You can use a reverse proxy + authentication to expose the ElasticSearch to the public internet, or have the ElasticSearch server and the HoneyPoke server share a private network.

## Index Setup
To properly use the Geo info sent by HoneyPoke, you need to setup the index **BEFORE** you add the data to ElasticSearch (don't start your HoneyPoke instances until you do this!).

In the Kibana interface, run the following in the Dev Tools console.
```
PUT honeypoke
{
  "mappings": {
    "connection": {
        "properties": {
            "location": {
              "type": "geo_point"
             }
        }
    }
  }
}
```

## HoneyPoke Config
* Set the URL to the ElasticSearch server in the config, and set the `active` property to true for `elasticsearch`. (`verify` is used to configure if the SSL cert is verified, useful if using a self-signed cert)
* Add the IP address of the ElasticSearch server to the `ignore_watch` list to avoid recording connections to the server as missed ports.