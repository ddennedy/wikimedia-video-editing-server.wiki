wikimedia.meltvideo.com is a CNAME for researcher1907.fnf.archive.org

User dan is a sudoer.

## Install Packages
`apt-get install ntp beanstalkd mysql-server php5 php5-mysqlnd php5-curl php5-cli ssl-cert ca-certificates git curl libxml2 vim xvfb`

## Create self-signed certificate for Apache
Using these instructions:
https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-14-04

    a2enmod ssl
    service apache2 restart
    mkdir /etc/apache2/ssl
    openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt
    vim /etc/apache2/sites-available/default-ssl.conf
    a2ensite default-ssl.conf
    service apache2 reload
    curl -k https://wikimedia.meltvideo.com

## Configure PHP
    printf "upload_max_filesize=0\npost_max_size=0\n" > /etc/php5/apache2/conf.d/99-my.ini
    service apache2 reload

## Configure MySQL
    mysql_secure_installation
    printf "[mysqld]\nwait_timeout=31536000\n" > /etc/mysql/conf.d/my.cnf
    service mysql restart

## Configure beanstalkd
Change it to use a persistence log:
    vim /etc/default/beanstalkd
Uncomment BEANSTALKD_EXTRAS.
    service beanstalkd restart

## Setup Web App
    cd /var/www
    git clone https://github.com/ddennedy/wikimedia-video-editing-server.git php
    cd php
    curl -sS https://getcomposer.org/installer | php
    php composer.phar install
    install -o www-data -g www-data -d /var/www/php/uploads /var/www/php/transcodes
    chgrp www-data /var/www/php/application/logs
    chmod g+w /var/www/php/application/logs

Change the DocumentRoot in /etc/apache2/site-enabled/000-default.conf and default-ssl.conf and restart apache.

    mysql -u root -p < other/schema.sql
    openssl genrsa -out mediawiki-oauth-key.pem 4096

Use the RSA private key to register the MediaWiki OAuth consumer. Save the issued consumer token and secret. Here is how to get the public key.

    openssl rsa -in mediawiki-oauth-key.pem -pubout

In application/config/app.php, configure:
* $config['oauth_consumer_token']
* $config['oauth_consumer_secret']
* $config['upload_path']
* $config['transcode_path']
* $config['beanstalkd_host']

## Install MLT, FFmpeg and Friends
I am using a Kdenlive nightly build (kdenlive-ubuntu12.04-x86_64-20150219.tar.bz2) for this since it is more recent than packages, self contains many updated dependencies. Originally, I wanted to use Shotcut, since it is a little more controlled and tested; however, it uses Qt 5, and the kdenlivetitles rendering incorrectly on Qt 5.

    cd opt
    wget http://builds.meltytech.com/kdenlive/kdenlive-ubuntu12.04-x86_64-20150219.tar.bz2
    tar -xjf kdenlive-ubuntu12.04-x86_64-20150219.tar.bz2
    apt-get install -y libsamplerate0 bzip2 libcairo2 libpixman-1-0 libxcb-render0 libxrender1 libsox2 libgdk-pixbuf2.0-0 libtheora0 libgtk2.0-0 libexif12 libjack-jackd2-0 libsdl1.2debian libfftw3-3 libxslt1.1 libgstreamer-plugins-base0.10-0
    apt-get install -y amb-plugins blepvco blop cmt fil-plugins invada-studio-plugins-ladspa ladspa-foo-plugins mcp-plugins omins rev-plugins swh-plugins tap-plugins vco-plugins wah-plugins zam-plugins
    apt-get install -y $(apt-cache --quiet --names-only search '^ttf-.+' | awk '{print $1}' | xargs)
    apt-get install -y librsvg2-common

## Install Upstart Jobs
    cp /var/www/php/other/upstart/ves-* /etc/init
    start ves-validator
    start ves-all-transcoders
    start ves-all-renderers
    start ves-publisher
    start ves-archiver

## Install the Kdenlive Wipe Files
    git clone git://anongit.kde.org/kdenlive

## Other
    sudo locale-gen de_DE de_DE.UTF-8

The Shotcut melt built is built against Qt 5, which is causing problems with animated kdenlive titles. Therefore, I downloaded a nightly build from http://builds.us.meltytech.s3.amazonaws.com/kdenlive/kdenlive-ubuntu12.04-x86_64-20150219.tar.bz2
and extracted it to /opt. Then, I modified the Upstart jobs in /etc/init/ves-renderer.conf and changed INSTALL_DIR to /opt/kdenlive. I commented out QT_PLUGIN_PATH and QML2_IMPORT_PATH. Then, I had to apt-get install libqt4-xml libqt4-svg libqt4-opengl. sudo restart ves-all-renderers
