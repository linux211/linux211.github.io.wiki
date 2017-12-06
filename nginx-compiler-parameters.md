## old version
```
[root@I-APIGW-LB03 conf]# /opt/onframework/nginx/sbin/nginx -v
nginx version: nginx/1.8.0
[root@I-APIGW-LB03 conf]# /opt/onframework/nginx/sbin/nginx -V
nginx version: nginx/1.8.0
built by gcc 4.3.4 [gcc-4_3-branch revision 152973] (SUSE Linux) 
built with OpenSSL 1.0.2e 3 Dec 2015
TLS SNI support enabled
configure arguments: --prefix=/opt/onframework/nginx --with-ld-opt=-Wl,-rpath,/opt/onframework/nginx/luajit/lib --with-http_ssl_module --with-http_flv_module --with-http_stub_status_module --with-http_gzip_static_module --add-module=/opt/onframework/nginx-build/ngx_devel_kit-0.2.19/ --add-module=/opt/onframework/nginx-build/lua-nginx-module-0.9.16 --add-module=/opt/onframework/nginx-build/nginx_upstream_check_module-master/ --with-pcre=/opt/onframework/nginx-build/pcre-8.38 --with-zlib=/opt/onframework/nginx-build/zlib-1.2.7 --with-openssl=/opt/onframework/nginx-build/openssl-1.0.2e --add-module=/opt/onframework/nginx-build/modsecurity-2.9.0/nginx/modsecurity
```
## new version
```
[root@I-APIGW-LB02 sbin]# ./nginx -v
nginx version: nginx/1.9.0
[root@I-APIGW-LB02 sbin]# ./nginx -V
nginx version: nginx/1.9.0
built by gcc 4.3.4 [gcc-4_3-branch revision 152973] (SUSE Linux) 
built with OpenSSL 1.0.2a 19 Mar 2015
TLS SNI support enabled
configure arguments: --prefix=/opt/onframework/nginx --with-ld-opt=-Wl,-rpath,/opt/onframework/nginx/luajit/lib --with-http_ssl_module --add-module=/tmp/tdp/ngx_devel_kit-0.2.19/ --add-module=/tmp/tdp/lua-nginx-module-0.9.16 --add-module=/tmp/tdp/nginx_upstream_check_module-master/ --with-pcre=/tmp/tdp/pcre-8.36 --with-zlib=/tmp/tdp/zlib-1.2.7 --with-openssl=/tmp/tdp/openssl-1.0.2a
```
