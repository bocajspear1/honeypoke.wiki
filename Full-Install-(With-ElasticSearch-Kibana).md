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

We need to set an index to make sure the geo-location data is properly dealt with. Access the Kibana interface (at `https://<YOUR_DOMAIN_HERE>`) and go to the `Dev Console`. Run the following in the console:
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
### Firewall
To protect this server, set the following firewall rules. These will allow only the necessary ports to be accessed.
```
iptables -I INPUT 1 -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport <SSH_PORT> -j ACCEPT
iptables -I INPUT 3 -s <HONEYPOKE_IP> -p tcp --dport <ES_PORT> -j ACCEPT # This is for HoneyPoke servers to access ElasticSearch
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -j DROP
ip6tables -P INPUT DROP # We don't need IPv6
```

Save with `service netfilter-persistent save`

> Be sure to save!!!!!!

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

Install `libmaxminddb` using the instructions from https://github.com/maxmind/libmaxminddb. (This library is required to speed up the IP to geo-location conversion)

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
* Set the ElasticSearch logger `active` to `true` to use it. You'll probably want to disable the file logger (set it to `false`.
* Configure the `server` key to reflect the location of the ElasticSearch/Kibana server. (If using SSL and Let's Encrypt, be sure to use the domain name).
* Set the `ignore_watch` to the IP of the ElasticSearch/Kibana server to keep connections going there from being logged as missed ports.
* Set `ssh_port` to the port you chose for SSH. This also keeps your SSH server from being picked up as a missed port.
* If you want, edit the ports.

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
### Disable systemd-resolved:

`systemd-resolved` is used by systemd to cache DNS requests, and annoyingly is listening on port 53, even on a server instances (why?). We'll need to get rid of this.

```
sudo service systemd-resolved stop
sudo systemctl disable systemd-resolved
vi /etc/resolv.conf # Set your nameservers yourself
```
## 3. Start HoneyPoke

For the sake of debugging, I usually run HoneyPoke in a `tmux` instance and detach when I'm done. This allows me to easily see errors without having HoneyPoke stop when I disconnected from the server.

Run `tmux`:
```
tmux
```
You'll get a new console.

Run HoneyPoke:
```
sudo python3 start.py --config config.json
```

If your getting "port in use" errors, be sure nothing is listening on those ports (did you change for ssh port? etc.). Also, this can mean the port is still being used for a dead connection. If you wait, these will go away. Check port info with `netstat`.

If you set your ElasticSearch config wrong, you'll get errors when something touches HoneyPoke, so stick around to verify there are no errors.

Detach `tmux` using `Ctrl-b d`.

# Finishing Up

To view data in Kibana, you need to configure it with the index. Do this by going to `Management > Index Patterns > Create Index Pattern`. In the text box, put `honeypoke*` and select it in the list below. Then press next. Set the time field name to `time`, then press `Create index pattern`. Look at Kibana docs to see how to use it for cool visualizations and graphs.

Enjoy your honeypot!
