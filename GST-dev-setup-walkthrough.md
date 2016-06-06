### Install vagrant plugins
vagrant plugin install vagrant-cachier

vagrant plugin install vagrant-vbguest

### Install Oracle Instant client plus php oci extension
Download oracle-instantclient11.2-basic-11.2.0.3.0-1.i386.rpm  oracle-instantclient11.2-sqlplus-11.2.0.3.0-1.i386.rpm and oracle-instantclient11.2-devel-11.2.0.3.0-1.i386.rpm and place them into modules/oci8/files
 
### Setup Oracle db server
Create a new vagrant project outside this setup:
    git clone git@github.com:spaceo/vagrant-ubuntu-oracle-xe-gst.git
    
    cd vagrant-ubuntu-oracle-xe-gst

Download [Oracle Database 11g Express Edition] for Linux x64. Place the file oracle-xe-11.2.0-1.0.x86_64.rpm.zip in the directory modules/oracle/files of the project

    vagrant up

After provisioning the db server should be reachable at 192.168.50.5:1521.

A connection example:

    kf_download_test/kf_download_test@//192.168.50.5:1521/XE

### Setup Drupal/Postgres box
    Clone this repository. Cd into the checkout an run:
    vagrant up

### Opret htdocs
    cd PARROT_ADAPT_DIR/sites
    mkdir kms.dev
    cd kms.dev
    svn co svn+ssh://svnhost/data/subversion/drupal/kms/trunk/htdocs
    cd htdocs/sites/default/
    rm settings.php

lav USER.settings.php

    ln -s USER.settings.php settings.php

vim USER.settings.php:

    array (
      'default' =>
         array (
           'database' => 'gst',
           'username' => 'vagrant',
           'password' => 'vagrant',
           'host' => 'localhost',
           'port' => '',
           'driver' => 'pgsql',
           'prefix' => '',
         ),
       ),

### Drush make
    cd PARROT_ADAPT_DIR/sites/kms.dev/htdocs/profiles/kms
    drush make kms.start.make htdocs

    cp -r htdocs/* ../../
    cp -r htdocs/.htaccess ../../
    rm -rf htdocs

### Opret db
    cd PARROT_ADAPT_DIR
    scp salvia:/home/drupal/kms.dev/sql/kms_live.sql .

vagrant ssh:

    pg_restore -i -h localhost -U vagrant -d gst -v "/vagrant/kms_live.sql"
(default pw: vagrant)

### Små db justeringer
vagrant ssh:

    sudo -u postgres psql

    ALTER DATABASE gst SET bytea_output = 'escape';
    
    ALTER DATABASE gst OWNER TO vagrant;

### Sync files
på egen maskine:

    cd PARROT_ADAPT_DIR

    rsync -avz salvia:/home/drupal/kms.dev/htdocs/sites/default/files/ sites/kms.dev/htdocs/sites/default/files/

### Initiate
    vagrant provision

### Ret /etc/hosts
vim /etc/hosts:
    127.0.0.1 kms.dev

