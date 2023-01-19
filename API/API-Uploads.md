## GET
Component does not handle `GET` requests.

## POST
```
POST /violet/api.php?q=upload&target=<target>
Authorization: Bearer <JWT>
Content-Type: multipart/form-data
X-Requested-With: XMLHttpRequest

directory <url>
uploads[]
```

The `target` parameter can be either `media` or `plugins`. The former is for uploading media files, the latter for installing plugins.

The `directory` form data specifies the target url for media file uploads. Must be `/plugins` for plugin upload.

The `uploads[]` form data specifies the uploaded files.
