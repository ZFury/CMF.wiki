Comment module is used (obviously) for commenting specific entities. Let's look how it works. 

### How it works
* Open your application in browser, go to a dashboard and choose _Comment/All entities_ (url=/comment/management/index). Here it is a list of entities that can have comments. By default, there is an entity of type _Test_ with alias _test_. It means, that if there are created objects of class _Test_ you will be able to comment them. Of course, for testing purposes, we have already created an entity of this class for you (you can see it if you go to a dashboard _TestingFeatures/TestUsers_ url=/test/management/index). 

* Now let's try to make our first comment. Go to a dashboard and choose _TestingFeatures/WriteComments_. Here you can see a list of entities of class _Test_ and a textarea where you can type a comment. Try to add it and look at the result. It is a base view of comments that includes user's email (cut to several characters), a date when he created it, possibilities to edit or delete this comment.

### Is it possible to comment comments?
Yes, of course it is possible, but this is disabled by default (for a lot of reasons). To enable this feature, just go to a dashboard Comment/Create entity and create an entity with alias _comment_ and choose _Comment\Entity\Comment_ and mark fields checked to enable visibility and possibility to comment. From this moment all your comments will have a button **Answer**, try it!

### How to comment custom made Entity?
If you have not already understood how to do it, or just forgot something, here are the steps you need to do.

* Step 1
Go to a dashboard Comment/Create entity and create an entity based on your custom made one. So you need to give it an alias and choose it from the list. Then mark as checked needed options
* Step 2
Create an object of your Entity (e.g. add a new row to a table in your db).
* Step 3
Create a controller for displaying this entity, and pass to a viewmodel 
```php
$commentService = $this->getServiceLocator()->get('Comment\Service\Comment'); 
```
Also, pass to a view an array of comments using this service  
```php
$comments = $this->getServiceLocator()
            ->get('Comment\Service\Comment')
            ->listComments($yourEntity->toArray());
```
Also, we need to check in the Controller (or in a view, if you want) if comments are visible for your entity. You must to get entityType->isVisible()
* Step 4
In a view somehow display this entity (if you want, of course) and generate a form for entering comments, using method from **_commentService_**:  
```php
$commentService->generateAddCommentForm($commentService->createForm(), $entityId, $entity);
```
* Step 5
Display comments using view helper
```<?php 
   if ($comments && $isVisible !== 0) {
       echo $this->comment('comment/index/partial/comment.phtml', $comments);
   }; ?>
```
Here we are checking if we passed comments to a view and if they are visible. Ok, I think that's all!