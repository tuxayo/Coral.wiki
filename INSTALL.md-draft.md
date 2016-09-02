# Dependencies
- A working Apache, MariaDB/MySQL, PHP stack
  - nginx should also work but it hasn't been field tested enough to be declared officially supported.
- PHP >= 5.5 There is no known issue with PHP 7 but it hasn't been field tested enough to be declared officially supported.
- the following php extensions
  - gettext (Linux: gettext.so in `php.ini` WAMP: enable `php_gettext`)
  - mysqli

# Install
## Download
### Latest release
http://coral-erm.org/download/
### From master: For developers and beta testers only
`git clone git@github.com:Coral-erm/Coral.git`

## Create databases
```bash
DB_ADMIN="MY_USERNAME"
ADMIN_PASS="MY_PASSPHRASE"
CORAL_DB_USER="MY_USERNAME"
CORAL_DB_PASS="MY_PASSPHRASE"
for module in auth resources licensing management organizations usage reports
do
  mysql -u $DB_ADMIN -p$ADMIN_PASS -e "CREATE DATABASE IF NOT EXISTS coral_$module_prod;"
  mysql -u $DB_ADMIN -p$ADMIN_PASS -e "CREATE DATABASE coral_$module_prod;"
  mysql -e "GRANT SELECT, INSERT, UPDATE, DELETE ON coral_"$module"_prod.* TO '$CORAL_DB_USER'@'localhost' IDENTIFIED BY '$CORAL_DB_PASS';"
done
```

