#nginx配置
    ./configure --prefix=/usr/local/nginx \
      --with-pcre=/home/pidan/tar/pcre-8.37 \
     --with-openssl=/home/pidan/tar/openssl-1.0.0e \
      --pid-path=/usr/local/nginx/logs/nginx.pid  \

#php配置
    ./configure --prefix=/usr/local/php \
    	--with-mysql=mysqlnd \
    	--with-pdo-mysql=mysqlnd \
    	--with-mysqli=mysqlnd \
    	--with-freetype-dir=/usr/local/freetype \
    	--with-gd=/usr/local/gd \
    	--with-zlib --with-libxml-dir=/usr/local/libxml2 \
    	--with-jpeg-dir=/usr/local/jpeg \
    	--with-png-dir \
    	--enable-mbstring=all \
    	--enable-mbregex \
    	--enable-shared \
    	--enable-fpm 

#这步不要忘记哦

    cp /home/pidan/tar/php-5.3.6/php.ini-development /usr/local/php/lib/php.ini

# 启动 #


    [root@localhost nginx]# ./sbin/nginx 
    nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
    ....
    nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
    nginx: [emerg] still could not bind()


 不能绑定80端口,80端口已经被占用
 (有时是自己装了apache,nginx等,还有更多情况是操作系统自带了apache并作为服务启动)
  解决: 把占用80端口的软件或服务关闭即可.
