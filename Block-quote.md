Displays a quote and its author.

## HTML
https://github.com/sebousan/hugolify-theme/blob/main/layouts/partials/blocks/templates/quote.html

## SASS
https://github.com/sebousan/hugolify-theme/blob/main/assets/sass/components/blocks/_quote.sass

## Frontmatter
```yml
blocks:
  - type: quote
    quote: ""
    author:
      title: ""
      text: ""
      image:
        src: ""
        alt: ""
```

## Netlify CMS
- Quote `object`
  - quote `string`
  - author `object`
    - title `string`
    - text `string`
    - image `object`
      - src `image`
      - alt `string`

## Params

> TODO
