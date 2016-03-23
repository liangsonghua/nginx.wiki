进入curl源码目录：

       usr/local/php/bin/phpize 
        ./configure --with-curl=/usr/local/curl  --with-php-config=/usr/local/php/bin/php-config
        Make && make install

运行`/usr/local/php/bin/phpize`时可能会报以下错误
> Configuring for:<br/>
> PHP Api Version:         20041225<br/>
> Zend Module Api No:      20060613<br/>
> Zend Extension Api No:   220060519<br/>
> Cannot find autoconf. Please check your autoconf installation and the<br/>
> $PHP_AUTOCONF environment variable. Then, rerun this script.<br/>


还可能出现以下错误 <br/>
> Cannot find autoheader. Please check your autoconf installation and the
> $PHP_AUTOHEADER environment variable. Then, rerun this script.

我们只需要执行

    export PHP_AUTOCONF=/usr/local/autoconf/bin/autoconf
    export PHP_AUTOHEADER=/usr/local/autoconf/bin/autoheader
成功后修改php.ini:

    extension_dir = "/usr/local/php/lib/php/extensions/no-debug-non-zts-20060922/"
    extension=curl.so


