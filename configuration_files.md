```
server_tokens off; 
proxy_buffer_size 16k;
proxy_buffers 8 32k;
proxy_busy_buffers_size 32k;

client_max_body_size 2g;
client_body_buffer_size 128k;
client_header_buffer_size 16k;
large_client_header_buffers 4 16k;

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header Host $http_host;
access_log logs/access.log compression;

add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";
add_header X-Frame-Options "DENY";
add_header X-Content-Type-Options "nosniff";
add_header X-Download-Options "noopen";

add_header X-XSS-Protection "1; mode=block;";
```