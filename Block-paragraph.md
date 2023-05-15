Displays a simple paragraph.

## HTML
https://github.com/hugolify/hugolify-theme/blob/main/layouts/partials/blocks/templates/paragraph.html

## SASS
https://github.com/hugolify/hugolify-theme/blob/main/assets/sass/components/blocks/_paragraph.sass

## Frontmatter
```yml
blocks:
  - type: paragraph
    title: ""
    text: ""
    grid: ""
    align: ""
    background: false
```

## Netlify CMS
- paragraph `object`
  - title `string`
  - text `markdown`
  - grid `select`
    - small
    - medium
    - large
    - full
  - align `select`
    - start
    - end
    - center
  - background `boolean`