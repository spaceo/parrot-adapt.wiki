

### Opret htdocs
cd sites

mkdir kms.dev

cd kms.dev

svn co svn+ssh://svnhost/data/subversion/drupal/kms/trunk/htdocs

cd htdocs/sites/kms.dev/htdocs/sites/default/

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
ssh salvia:

/home/drupal/kms.dev/scripts/sql/db-dump dev

på egen maskine:

cd PARROT_ADAPT_DIR

scp salvia:/tmp/kms_dev.sql .

vagrant ssh:

pg_restore -i -h localhost -U vagrant -d gst -v "/vagrant/kms_dev.sql"

## Sync files
på egen maskine:

cd PARROT_ADAPT_DIR

rsync -avz salvia:/home/drupal/kms.dev/htdocs/sites/default/files/ sites/kms.dev/htdocs/sites/default/files/

### Initiate
vagrant provision
