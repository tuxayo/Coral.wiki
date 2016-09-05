This document lists only the requirements and web install without using advanced features like external auth.
For [manual install](https://github.com/Coral-erm/Coral/wiki/CORAL-Technical-Documentation#manual-installation) and [external auth](https://github.com/Coral-erm/Coral/wiki/CORAL-Technical-Documentation#authentication), see the two previous links.

# Requirements/Dependencies
- A working Apache, MariaDB/MySQL, PHP stack
  - nginx can replace Apache
  - Reports module not yet compatible with MySQL 5.7 #110
- PHP >= 5.5 There is no known issue with PHP 7 but it hasn't been field tested enough to be declared officially supported.
- the following php extensions
  - gettext
    - Some Linux distros like Arch Linux: uncomment gettext.so in `php.ini`
    - Ubuntu 16:04 already installed but otherwise you would have to install the `php-gettext` package
    - WAMP: enable `php_gettext`
  - mysqli

# Web Install
## Download
### Latest release
http://coral-erm.org/download/
### From master: For developers and beta testers only
`git clone git@github.com:Coral-erm/Coral.git`

or

`git clone https://github.com/tuxayo/Coral.git`

## Create databases
Production instance: Change the passphrase because xxxxx is not a good one!
```sql
CREATE DATABASE coral_auth_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_auth_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_resources_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_resources_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_licensing_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_licensing_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_management_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_management_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_organizations_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_organizations_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_usage_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_usage_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
CREATE DATABASE coral_reporting_prod;
GRANT SELECT, INSERT, UPDATE, DELETE ON coral_reporting_prod.* TO 'coral'@'localhost' IDENTIFIED BY 'xxxxx';
```

## Create config files and set data directories permissions
**Warning: A production instance should have stricter permissions for the folders than the following.**
```shell
touch auth/admin/configuration.ini
chmod a+rw auth/admin/configuration.ini

touch resources/admin/configuration.ini
chmod a+rw resources/admin/configuration.ini
chmod a+w resources/attachments

touch licensing/admin/configuration.ini
chmod a+rw licensing/admin/configuration.ini

touch management/admin/configuration.ini
chmod a+rw management/admin/configuration.ini
chmod a+w management/documents/

touch organizations/admin/configuration.ini
chmod a+rw organizations/admin/configuration.ini

touch usage/admin/configuration.ini
chmod a+rw usage/admin/configuration.ini
chmod a+w usage/archive/
chmod a+w usage/sushistore/

touch reports/admin/configuration.ini
chmod a+rw reports/admin/configuration.ini
```
## Modules
The order is important.

We suppose that the coral base url is http://example.org/coral/

At the end of each module install, you will be told to remove `/MY_MODULE/install`, this step is optional for a dev instance.

### Auth
Go to http://example.org/coral/auth/install/

Follow the instructions.

### Resources
Go to http://example.org/coral/resources/install/

Follow the instructions.

Your Login ID: the same of the admin user that you created in the auth module.

#### Inter-operability settings for a dev instance
- Are you using the authentication module? yes
- If so, enter authentication database schema name: `coral_auth_prod`
- Are you using the licensing module? yes
- If so, enter the licensing database schema name: `coral_licensing_prod`
- Are you using the organizations module? yes
- If so, enter the organizations database schema name: `coral_organizations_prod`
- Are you using the usage module? yes

#### Additional config settings
- Would you like to enable alerts? yes
- Feedback Email Address - used for email address link on Resource page and for workflow notifications: `your-own-email-for-a-dev-instance@example.org`

### Licensing
Go to http://example.org/coral/licensing/install/

Follow the instructions.

Your Login ID: the same of the admin user that you created in the auth module.

#### Inter-operability settings for a dev instance
- Are you going to use the Terms Tool Add-On? yes
- Are you using the authentication module? yes
- If so, enter authentication database schema name: `coral_auth_prod`
- Are you using the organizations module? yes
- If so, enter organizations database schema name: `coral_organizations_prod`
- Are you using the resources module? yes
- If so, enter resources database schema name: `coral_resources_prod`
- Are you using the usage module? yes

### Management
Go to http://example.org/coral/management/install/

Your Login ID: the same of the admin user that you created in the auth module.

#### Inter-operability and other config settings
- Are you using the authentication module? yes
- If so, enter authentication database schema name: `coral_auth_prod`

##### Manually edit `management/admin/configuration.ini`
So the consortiums are used in the category list, the setup doesn't show this option.

Update the following options:
```
organizationsModule=Y
organizationsDatabaseName=coral_organizations_prod
```
### Organizations
Go to http://example.org/coral/organizations/install/

Follow the instructions.

Your Login ID: the same of the admin user that you created in the auth module.

#### Inter-operability and other config settings
- Are you using the authentication module? yes
- If so, enter authentication database schema name: `coral_auth_prod`
- Are you using the resource module? yes
- If so, enter the resource database schema name: `coral_resources_prod`
- Are you using the licensing module? yes
- If so, enter the licensing database schema name: `coral_licensing_prod`
- Are you using the usage module? yes


### Usage
Go to http://example.org/coral/usage/install/

Follow the instructions.

Your Login ID: the same of the admin user that you created in the auth module.

#### Inter-operability and other config settings
- Are you using the authentication module? yes
- If so, enter authentication database schema name: `coral_auth_prod`
- Are you using the licensing module? yes
- Are you using the organizations module? yes
- If so, enter the organizations database schema name: `coral_organizations_prod`
- Are you using the resource module? yes
- Are you going to use the outlier flagging feature when importing statistics? yes


### Reports
Go to http://example.org/coral/reports/install/

Follow the instructions.

## After modules install
### Production instance
- Remove write permissions on the config files
- Delete all the `/MY_MODULE/install`
- Ensure that all the `/MY_MODULE/admin/*` are not accessible from the web. (e.g. setup an .htaccess)

# Additional setup before actually using some modules
## Resource
Create a resource type in the admin before creating a resource.

## Management
Create a category in the admin before creating a document.