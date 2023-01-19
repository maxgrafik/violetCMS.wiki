## Data structure
```
{
    Frontmatter: {
        title: <string>,
        template: <string>,
        description: <string>,
        keywords: <string>,
        canonicalURL: <url>,
        redirectURL: <url>,
        robots: <string>,
        published: <boolean>,
        visible: <boolean>,
        date: <ISO date string> | null,
        publishDate: <ISO date string> | null,
        unpublishDate: <ISO date string> | null
    },
    Content: <string>, (Markdown)
    rootURL: <url> (the CMS root url)
}
```

## GET
`q=page&url=<url>`
Note: Not all frontmatter fields may be present.

## POST
`q=page[&draft=true]&url=<url>`
Sets page contents and frontmatter. You provide the data as described above (except `rootURL`) as message body. You don’t need to provide all frontmatter fields.

## Optional Parameter
### draft=true
Saves the page as draft.md - this is used by the preview function in admin backend. You probably don’t need this.
