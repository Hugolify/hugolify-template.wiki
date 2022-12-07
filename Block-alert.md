Displays an alert message with 3 different statutes 

## HTML
https://github.com/sebousan/hugolify-theme/blob/main/layouts/partials/blocks/templates/alert.html

## SASS
https://github.com/sebousan/hugolify-theme/blob/main/assets/sass/components/blocks/_alert.sass

## Frontmatter
```yml
blocks:
  - type: alert
    text: ""
    state: ""
    background: false
```

## Netlify CMS
- Alert `object`
  - Text `markdown`
  - State `select`
    - light
    - warning
    - danger
  - background `boolean`