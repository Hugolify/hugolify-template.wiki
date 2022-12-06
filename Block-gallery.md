Displays an images gallery

> TODO: add lightbox with legend and credit

## Frontmatter
```yml
blocks:
  - type: gallery
    title:
    text:
    column:
    gallery:
      image
        src:
        alt:
        legend:
        credit:
    background: false
```

## Netlify CMS
- Gallery `object`
  - Titre `string`
  - Text `string`
  - Column `number` [3…6]
  - Gallery `list`
    - Image `object`
      - Src `image`
      - Alt `string`
      - Legend `string`
      - Credit `markdown`
  - background `boolean`
