#Models according Graphene
##Introducing to Graphene Beans
Graphene allows you to create smart models, integrated with system storage using DAO pattern.

Btw every model must be serializable, storable and recoverable whenever we need!

Graphene beans make it possible using JSON modelling syntax for serialization and decoding, and storage drivers, for load and store every instance of your model/s.

##Creating bean
Create a directory in your module, named `Beans`, and create your bean, naming it `post.php`.
```PHP
<?php
/*
Posts.php
*/
namespace posts;                     // namespace must be the same of module namespace
use Graphene\models\Bean;            // Declaring use of Graphene Bean model
class Post extends Bean{             // Extend Graphene Bean model
   public function defineStruct(){   // This function returns your bean structure 
     return array(
	   'title' => Bean::STRING. Bean::NOT_NULL. Bean::NOT_EMPTY,
	   'text'  => Bean::STRING. Bean::NOT_NULL. Bean::NOT_EMPTY,
           'author'=> array(
                          'name'     => Bean::STRING. Bean::NOT_NULL. Bean::NOT_EMPTY,
	                  'surname'  => Bean::STRING. Bean::NOT_NULL. Bean::NOT_EMPTY,
                       )
     )
   }
}
?>
```
good! We have created a new serializable and storable model!
##Use your bean
But where and how can you use this model?
every bean can be used in every action in every module, but every bean are stored and loaded in different  scope based on module.
Every bean must be refer with
```PHP
use posts\Post
```
Graphene will tracks and require bean file for you!
###New instance
Beans are a object with an empty constructor, then every bean can be instantiate invoking an empty constructor.
```PHP
$post=new Post();
```
note: don't overload bean constructor, it will not work correctly.
###Set/get model fields
Graphene create for you getters and setters for every field in your bean structure, using camel case format after get or set keyword.
this is an example for first level setters
```PHP
$post->setTitle('My awesome post');
$post->setText('Text of my awesome post');
```
this is an example for lower levels setters, using underscore tokens `setFoo_bar_baz()`
```PHP
$post->setAuthor_name('John');
$post->setAuthor_surname('Black');
```
is the same for getters
```PHP
$title = $post->getTitle();
$text  = $post->getText();
$authorName    = $post->getAuthor_name();
$authorSurname = $post->getAuthor_surname();
```