Displays an alert message with 3 different statutes 

## HTML
https://github.com/hugolify/hugolify-theme/blob/main/layouts/partials/blocks/templates/alert.html

## SASS
https://github.com/hugolify/hugolify-theme/blob/main/assets/sass/components/blocks/_alert.sass

## Frontmatter
```yml
blocks:
  - type: alert
    text: ""
    state: ""
    background: false
```

## Netlify CMS
- alert `object`
  - text `markdown`
  - state `select`
    - light
    - warning
    - danger
  - background `boolean`