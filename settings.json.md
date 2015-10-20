##Creating file##
Create `settings.json` file into your project root pairs to Graphene folder and `.htaccess` or `web.config` file, and paste the following content.

```JSON
{
  "debug"        : false,
  "baseUrl"      : "",
  "frameworkDir" : "",
  "modulesUrl"   : "modules",
  "appName"      : "Graphene",
  "storageConfig" : {
    "driver"    : "CrudMySql2",
    "type"      : "mysql",
    "dbName"    : "graphene_db",
    "prefix"    : "gdb",
    "username"  : "root",
    "password"  : "mysql"
  },

  "log" : {
    "all"      : "logs/graphene.log",
    "requests" : "logs/requests.log",
    "warnings" : "logs/warnings.log",
    "errors"   : "logs/errors.log",
    "debug"    : "logs/debug.log"
  }
}
```

##File attributes##

###debug###
Enable/disable debug mode showing/hiding php errors on response

###frameworkDir###
Allows to select a framework directory or if isn't installed on root

###localhost###
Contains your server symbolic name

###storageConfig###
With storage config node you can select your storage driver and this settings. in mysql native case, you can set username and password of server, tables prefix and db name. 

###log###
Log node allows you to select log directories and files.