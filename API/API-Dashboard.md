## Data structure
```
{
    statistics: {
        today: <int>,
        week: <int>,
        month: <int>,
        byDay: [<int>, ...]
    },
    topTenURLs: [
        {url: <url>, count: <int>},
        ...
    ],
    lastModified: [
        {page: <string>, url: <url>, date: <string>},
        ...
    ]
}
```

## GET
`q=dashboard`

## POST
Component does not handle `POST` requests.
