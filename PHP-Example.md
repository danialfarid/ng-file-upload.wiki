Contributed by [PhilCowart](https://github.com/PhilCowart) and [JaisonErick](https://github.com/jaisonerick)
Updated by [Philip Saa](https://github.com/cowglow)

Often sending data to the server, along with the file itself, is needed. Using PHP you'll often use the `$_FILES` global to get the file itself and the `$_POST` global to get the other fields values. Here are two examples using ngf-upload to send files to PHP backend scripts.

## Sending additional data

```js
Upload.upload({
    url: 'api/upload-image.php', 
    method: 'POST',
    file: file,
    data: {
        'awesomeThings': $scope.awesomeThings,
        'targetPath' : '/media/'
    }
})
```

You can handle the data on the backend like this:

```php
  $filename = $_FILES['file']['name'];
  $meta = $_POST;
  $destination = $meta['targetPath'] . $filename;
  move_uploaded_file( $_FILES['file']['tmp_name'] , $destination );
```
