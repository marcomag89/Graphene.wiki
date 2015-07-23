In this tutorial we will create a new module named `tutorials`. This module contains part of the exercises that we will see in the various tutorial.
## Creating tutorial module
Every module is placed into a dedicated directory inside a module directory generally named `modules` into the root. You can change modules directory changing `settings.xml` file, changing `<modulesUrl>` entry.
###Folders and manifest
Create a directory named `tutorials` into `modules` folders.
Create a file into directory named `manifest.xml` and edit it so:
```JSON
{
    "v": "0.1.1",
    "info": {
        "version": "0.0.0.1",
        "name": "com.appexample.examples",
        "namespace": "examples",
        "author": "Name Surname [your@mail.com]",
        "support": "yourmodulesupport.com"
    },
    "actions": [...]
}
```
we have crated a module with domain `yourapp.domain/examples/`.

for more information of `manifest.xml` file, you can see manifest specification in **this page**
##Adding action
Every module needs action for work.
###Action manifest
as first thing we must declare new action `HELLO_WORLD` into `manifest.json` of just created module, adding a child nodes of `action` node, so:
```JSON
        {
            "method": "get",
            "query": "hello",
            "name": "HELLO_WORLD",
            "handler": "HelloWorld@helloWorld_actions/HelloWorld.php"
        }	
```
this action will be called at `yourapp.com/examples/hello` with `GET` method.
###Action handler
into the manifest we are declared `HELLO_WORLD` action handler has contained into `helloWorld_actions/HelloWorld.php` file with class named `HelloWorld`.

Then let's create file and directory **inside modules root path**
**File `helloWorld_actions/HelloWorld.php`**
```PHP
namespace examples; //must be the same of module, defined into manifest.json file
use Graphene\controllers\Action;

class HelloWorld extends Action{
    public function run ()
    {
        $this->sendMessage('Hello world');
    }
}
```

now, we have created first action at `yourapp.com/examples/hello` with `GET` method.

```JSON
{
    "Message": {
        "message": "Hello world"
    }
}
```