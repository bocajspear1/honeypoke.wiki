This is a full installation of HoneyPoke with ElasticSearch 6 and Kibana 6. I did this on a public server with [DigitalOcean](https://www.digitalocean.com/). All hosts were Ubuntu 18.04.


# ElasticSearch/Kibana Server

## 1. Install Dependencies and Software

### Add ElasticSearch/Kibana Repos:

```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
apt-get update
```

### Install Dependencies and Software:

Install our dependencies and tools (Nginx is for reverse proxy to access stuff):
```
apt-get install default-jre apache2-utils nginx iptables-persistent
```
Then install ElasticSearch and Kibana (This order makes sure Java is installed first).
```
apt-get install elasticsearch kibana
```

## 2. Configuring

### SSL Certificate with Let's Encrypt

We'll need SSL to secure our communications. Thanks to Let's Encrypt, we can do this for free. I just followed the tutorial here: https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/ to get `certbot` setup. 

After we do that, we should edit the config to add our reverse proxies. Edit `vi /etc/nginx/sites-enabled/default` to do this.

> Do this after running `certbot` as it will edit the default config.

In the default server, remove the lines regarding listening on 443. We're going to add a proxy with that config, so we don't need the default. The other lines added by `certbot`, cut them and save them for later. 

### Add Reverse Proxies

Add the following config to the file. Put the cut `certbot` config where `<PUT CERTBOT CONFIG HERE>` is, some port for the HoneyPoke instances to communicate with ElasticSearch in `<SOME_PORT>`, and be sure to set your domain at `<YOUR_DOMAIN_HERE>`. 
```

server {
	listen *:<SOME_PORT> ssl;
 	server_name <YOUR_DOMAIN_HERE>;
  	access_log /var/log/nginx/es.log;
  	error_log /var/log/nginx/es.log;
	
	<PUT CERTBOT CONFIG HERE>

 	location / {
    		proxy_pass http://localhost:9200;
    		proxy_set_header Host $host;
    		proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
    		auth_basic "Restricted";
    		auth_basic_user_file /etc/nginx/es.htpasswd;
  	}
}

server {
        listen *:443 ssl;
        server_name <YOUR_DOMAIN_HERE>;
        access_log /var/log/nginx/kib.log;
        error_log  /var/log/nginx/kib.log;
	
	<PUT CERTBOT CONFIG HERE>

        location / {
                proxy_pass http://localhost:5601;
                proxy_set_header Host $host;
                proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
                auth_basic "Restricted";
                auth_basic_user_file /etc/nginx/ki.htpasswd;
	}
}
```

This will set up reverse proxies that are protected with HTTP authentication. Set those passwords with the following commands:
```
htpasswd -c /etc/nginx/es.htpasswd <USER>
htpasswd -c /etc/nginx/ki.htpasswd <USER>
```
`es.htpasswd` is for accessing ElasticSearch, `ki.htpasswd` is for accessing Kibana.

Restart nginx with `service nginx restart`.

### Setup ElasticSearch with an Index 

From [here](ElasticSearch-and-Kibana-Setup).

We need to set an index to make sure the geo-location data is properly dealt with. Access the Kibana interface and go to the `Dev Console`. Run the following in the console:
```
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

# HoneyPoke Server

## 1. Update and Pre-reqs

Be sure to upgrade. This server will be exposed with no firewall against the internet. (Kinda the point though...)

```
apt-get update 
apt-get dist-upgrade
```

To protect your server and to be able to run HoneyPoke with port 22, change your SSH server's port. 

## 2. Install Dependencies

Install most dependencies from apt:
```
apt-get install python3-pip python3-dev libpcap-dev tmux git build-essential
```

Install `libmaxminddb` using https://github.com/maxmind/libmaxminddb.

## 3. Getting HoneyPoke

```
git clone https://github.com/bocajspear1/honeypoke.git
cd honeypoke/
pip3 install -r requirements3.txt 
```

## 4. Configuring

### Config File
Copy the default config.
```
cp config.json.default config.json
```

Edit the config with the following:
*

### Prepare the Environment
Set the proper permissions for the `large` and `log` directories. These will store larger/binary files and logs respectively. `logs` is important as it contains the file `missed.json` which stores what ports are being missed by HonePoke and how many times they have been requested.
```
chmod 775 logs/
chown nobody:nogroup logs/
chmod 775 large/
chown nobody:nogroup large/
```
By default, a ports use SSL, so you'll need to generate a SSL certificate. A self-signed cert can be generated quickly using the following:
```
openssl req -new -x509 -days 365 -nodes -out honeypoke_cert.pem -keyout honeypoke_key.pem
```

