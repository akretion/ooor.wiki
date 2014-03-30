## Common
The endpoint services in Common are generic OpenERP server utilities not bound to any database

* login
* logout
* ir_get
* ir_set
* ir_del
* about
* ooor_alias_login
* timezone_get
* get_available_updates
* get_migration_scripts
* get_server_environment
* login_message
* check_connectivity
* about
* get_stats
* list_http_services
* version
* authenticate
* get_available_updates
* set_loglevel
* get_os_time
* get_sqlcount


## DB (Database)
Used to manage databases

* get_progress
* drop
* dump
* restore
* rename
* db_exist
* list
* change_admin_password
* list_lang
* server_version
* migrate_databases
* create_database
* duplicate_database

## Object
Once you are authenticated to a specific database you can do CRUD and invoke methods upon the OpenERP business objects using the Object service.

See other wiki pages

## Report
The Report services are dedicated to printing reports. You can eventually trigger a report computation and return immediately and download the report a few tenths of seconds layer when it's ready.

* report
* report_get
* render_report