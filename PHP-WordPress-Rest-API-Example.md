
In the front-end
```
Upload.upload({
    url: 'wp-json/wp/v2/media', 
    method: 'POST',
    file: file,
    headers: {
        "Content-Disposition": "attachment; filename:file-name.png",
        "content-type": "image/png",
        "data-binary": "@/home/user/file-name.png"
})
```
