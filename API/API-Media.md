## Data structure
```
{
    currentURL: <url>,
    files: [
        {
            name: <string>,
            type: <string>, (MIME-Type | 'directory')
            url: <url>
        },
        ...
    ],
    rootURL: <url>
}
```

## GET
`q=media&url=<url>`
The `url` parameter specifies which directory you want to get. Starting from the root of the media directory: `/media`.

## POST
`q=media&action=<action>`
Depending on the `action` parameter you provide different data:

## Actions
### rename
```
{
    file: <url>, (url of file to rename)
    name: <string> (new name)
}
```
Renames the given file/directory.

### move
```
{
    fileList: [<url>, ...],
    target: <url>
}
```
Moves the given files/directories to target.

### delete
```
{
    fileList: [<url>, ...]
}
```
Deletes the given files/directories.

### createdir
```
{
    target: <url>
}
```
Creates a new 'untitled' directory in target.
