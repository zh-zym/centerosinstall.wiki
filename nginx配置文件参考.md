##nginx config
    user  www www;
    
    worker_processes auto;
    
    error_log  /www/wwwlogs/nginx_error.log  crit;
    
    pid        /www/server/nginx/logs/nginx.pid;
    
    #Specifies the value for maximum file descriptors that can be opened by this process.
    worker_rlimit_nofile 102400;
    
    events
        {
            use epoll;
            worker_connections 102400;
            multi_accept on;
        }
    
    http
        {
            include       mime.types;
            default_type  application/octet-stream;
    
            server_names_hash_bucket_size 128;
            client_header_buffer_size 32k;
            large_client_header_buffers 4 32k;
            client_max_body_size 300m;
    
            sendfile   on;
            tcp_nopush on;
    
            keepalive_timeout 60;
    
            tcp_nodelay on;
    
            fastcgi_connect_timeout 300;
            fastcgi_send_timeout 300;
            fastcgi_read_timeout 300;
            fastcgi_buffer_size 64k;
            fastcgi_buffers 4 64k;
            fastcgi_busy_buffers_size 128k;
            fastcgi_temp_file_write_size 256k;
            fastcgi_intercept_errors on;
    
            gzip on;
            gzip_min_length  1k;
            gzip_buffers     4 16k;
            gzip_http_version 1.1;
            gzip_comp_level 2;
            gzip_types     text/plain application/javascript application/x-javascript text/javascript text/css application/xml;
            gzip_vary on;
            gzip_proxied   expired no-cache no-store private auth;
            gzip_disable   "MSIE [1-6]\.";
    
            limit_conn_zone $binary_remote_addr zone=perip:10m;
        limit_conn_zone $server_name zone=perserver:10m;
    
            server_tokens off;
            access_log off;
    
        upstream  TOMCAT {
            server   localhost:8080  weight=1 max_fails=2 fail_timeout=30s;
            keepalive 300;
        }
        server {
                listen 80 default_server;
                server_name wechat.benrenwangluo.cn;
    
                location ~ .*\.(gif|jpg|jpeg|png)$
                {
                    proxy_pass http://TOMCAT;
                    expires      30d;
                }
    
                location ~ .*\.(js|css)?$
                {
                    proxy_pass http://TOMCAT;
                    expires      12h;
                }
    
                location = /wechat/service {
                        proxy_pass http://localhost:8081;
                        proxy_set_header Host  $Host;
                        proxy_set_header x-forwarded-for $remote_addr;
                        proxy_set_header X-Real-IP $remote_addr;
                        add_header Cache-Control no-store;
                        add_header Pragma  no-cache;
                        proxy_http_version 1.1;
                        proxy_set_header Connection "";
                }
                location / {
                        proxy_pass http://TOMCAT;
                        proxy_set_header Host  $Host;
                        proxy_set_header x-forwarded-for $remote_addr;
                        proxy_set_header X-Real-IP $remote_addr;
                        add_header Cache-Control no-store;
                        add_header Pragma  no-cache;
                        proxy_http_version 1.1;
                        proxy_set_header Connection "";
                }
                access_log  /www/wwwlogs/access.log;
        }
        include /www/server/panel/vhost/nginx/*.conf;
    }
