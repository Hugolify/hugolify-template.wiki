Displays a centered button.

## HTML
https://github.com/sebousan/hugolify-theme/blob/main/layouts/partials/blocks/templates/cta.html

## SASS
https://github.com/sebousan/hugolify-theme/blob/main/assets/sass/components/blocks/_cta.sass

## Frontmatter
```yml
blocks:
  - type: cta
    title: ""
    text: ""
    cta:
      text: ""
      url: ""
      blank: false
    background: false
```

## Netlify CMS
- CTA `object`
  - title `string`
  - text `string`
  - button `object`
    - text `string`
    - url `string`
    - blank `boolean`
  - background `boolean`