# Home

```
query {
  version {
    comics {
      about
      link
      logo
      name
    }
  }
}
```

# Feed
**Note:** `name` argument is a ENUM
```
query {
  feed(name: xkcd, limit: 10, offset: 0) {
    id
    title
    description
    imageURL
    published
    link
  }
}
```