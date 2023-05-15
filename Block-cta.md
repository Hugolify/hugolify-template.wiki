Displays a centered button.

## HTML
https://github.com/hugolify/hugolify-theme/blob/main/layouts/partials/blocks/templates/cta.html

## SASS
https://github.com/hugolify/hugolify-theme/blob/main/assets/sass/components/blocks/_cta.sass

## Frontmatter
```yml
blocks:
  - type: cta
    heading:
      surtitle: ""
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
  - heading `object`
    - surtitle `string`
    - title `string`
    - text `string`
  - button `object`
    - text `string`
    - url `string`
    - blank `boolean`
  - background `boolean`