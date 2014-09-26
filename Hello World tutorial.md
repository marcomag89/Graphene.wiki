In this tutorial we will create a new module named `tutorials`. This module contains part of the exercises that we will see in the various tutorial.
## Creating tutorial module
Every module is placed into a dedicated directory inside a module directory generally named `modules` into the root. You can change modules directory changing `settings.xml` file, changing `<modulesUrl>` entry.
###Folders and manifest
Create a directory named `tutorials` into `modules` folders.
Create a file into directory named `manifest.xml` and edit it so:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<module v="0.0.0.1">
	<info>
		<version>0.0.0.1</version>
		<name>com.graphene.examples</name>
		<authorName>Your Name</authorName>
		<authorEmail>your@mail.com</authorEmail>
		<support>www.graphene-examples.com</support>
	</info>
	<namespace>examples</namespace>
	<domain>examples</domain>
	<doc>doc/examplesDoc.xml</doc>
	<beansPath>beans</beansPath>
</module>
```
we have crated a module with domain `yourapp.domain/examples/`.

for more information of `manifest.xml` file, you can see manifest specification in **this page**
##Adding action
Every module needs action for work.
###Action manifest
as first thing we must declare new action `HELLO_WORLD` into `manifest.xml` of just created module, adding a child node of `<module>` node, so:
```XML
<actions>
   <action>
	<name>HELLO_WORLD</name>
	<query>hello</query>
	<requestMethod>GET</requestMethod>
	<handler>tutorials\HelloWorld</handler>
	<handlerFile>helloWorld_actions/HelloWorld.php</handlerFile>
   </action>
</actions>
```
this action will be called at `yourapp.domain/examples/hello` with `GET` method.
###Action handler
into the manifest we are declared `HELLO_WORLD` action handler has contained into `helloWorld_actions/HelloWorld.php` file with class named `HelloWorld`.

Then let's create file and directory **inside module root**
**File `helloWorld_actions/HelloWorld.php`**
```PHP
namespace examples;
use Graphene\controllers\Action;

class HelloWorld extends Action{
    public function run ()
    {
        $this->sendMessage('Hello world');
    }
}
```
now, we have created first action at `yourapp.domain/examples/hello` with `GET` method.
```JSON
{
    "Message": {
        "message": "Hello world"
    }
}
```