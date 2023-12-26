If you want realtime updates of the "Motion Alarm" sensor with push notifications, Home Assistant must reside behind a reverse proxy due to malformed requests sent by the Imou API. Specifically,. HTTP requests sent by the Imou API server to Home Assistant are somehow malformed, causing HA to reject the request (404 error, without any evidence in the logs). A reverse proxy like NGINX in front of Home Assistant without any special configuration takes care of cleaning out the request, hence this is a requirement.

If running Home Assistant in Supervised mode, you can install and configure the "Nginx Proxy Manager Add-on" which has been tested and works fine.
Please note "NGINX Home Assistant SSL proxy Addon" instead is not able to handle the malformed requests sent by Imou.

If you are instead using a custom nginx proxy, the following is a sample configuration `nginx.conf` file you can use. Please note before using it:

- Replace `<home_assistant_ip>` with the IP address of your Home Assistance instance
- If using SSL:
  - Uncomment the commented lines
  - Place your certificate, private key and dhparms files in a directory accessible by nginx (`/ssl` in the example below)
  - If you don't have a dhparms file, generate one by running `openssl dhparam -dsaparam -out dhparams.pem 4096 > /dev/null`
- If serving multiple domains, customize the `server_name` directive. In this case, ensure there is no other server block with a catchall `server_name _` directive otherwise the malformed requests sent by Imou will be routed somewhere else
- If you need to debug the incoming requests, change `access_log /dev/stdout info` into `access_log /dev/stdout debug` and you will see the content of any POST requests

```
user  nginx;
worker_processes  auto;

error_log  stderr;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    server_tokens off;
    server_names_hash_bucket_size 64;
    log_format  info  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    log_format debug '[$time_local] "$request" "$status" "$request_body"';

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    server {
        server_name _;
        ssl_session_timeout 1d;
        ssl_session_cache shared:MozSSL:10m;
        ssl_session_tickets off;
        #ssl_certificate /ssl/fullchain.pem;
        #ssl_certificate_key /ssl/privkey.pem;
        #ssl_dhparam /ssl/dhparams.pem;

        #listen 443 ssl http2;
        listen 80;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

        proxy_buffering off;

        location /{
            access_log /dev/stdout info;
            proxy_pass http://<home_assistant_ip>:8123/;
            proxy_set_header Host $host;
            proxy_redirect http:// https://;
            proxy_http_version 1.1;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
        }

    }

}
```