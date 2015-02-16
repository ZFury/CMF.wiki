Comment module is used (obviously) for commenting specific entities. Let's look how it works.  

### Test how it works
1. Open your app in browser and go to `dashboard`  
2. Choose `Comment -> Write Comments`.  

### Is it possible to comment comments?
Yes, but this is disabled by default (for a lot of reasons). To enable this feature:  
1. Go to a `dashboard`and choose `Comment -> Create entity`  
2. Create an entity with alias _comment_ and choose _Comment\Entity\Comment_. Also mark all fields
checked to enable visibility and possibility to comment. From this moment all your comments will have a button **Answer**, try it!  

### How to comment custom made Entity?
    1. Go to a `dashboard` `Comment -> Create entity` and create an entity based on your custom made one. So you need to give it an _alias_ and choose it from the _list of entities_. Then mark needed options as checked.  
    2. Create an object of your Entity (e.g. add a new row to a table in your db).  
    3. Create a controller for displaying this entity, and pass it to a viewmodel with `Comment\Service\Comment`
```php
$commentService = $this->getServiceLocator()->get('Comment\Service\Comment'); 
```
        3.1 Also, pass to a view an array of comments using this service  
```php
$comments = $commentService->treeByEntity($entity); //$entity is an object of your entity
```
        3.2 Then we need to check if comments are visible for your `$entityType`. You must get 
```php
$entityType->isVisible()
```
    4. In a view somehow display this entity (if you want, of course) and generate a form for entering comments using method from `$commentService`:  
```php
$commentService->getAddCommentForm($commentService->createForm(), $entityId, $entityAlias);
```
    5. Display comments using view helper
```php 
   if ($comments && is_array($comments) && count($comments)) {
       echo $this->comment($comments);
   };
```
That's all, pretty simple, ha!