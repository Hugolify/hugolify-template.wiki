Displays latest items from posts, projects, case studies or publications.

## HTML
https://github.com/sebousan/hugolify-theme/blob/main/layouts/partials/blocks/templates/latest.html

## SASS
https://github.com/sebousan/hugolify-theme/blob/main/assets/sass/components/blocks/_latest.sass

## Frontmatter
```yml
blocks:
  - type: latest
    section: ""
    title: ""
    text: ""
    count: ""
    show_more: true
    background: false
```

## Netlify CMS
- Latest `object`
  - section `select` (from availableTypeSection)
    - posts
    - projects
    - casestudies
    - publications
  - title `string`
  - text `string`
  - count `number` [1…]
  - show_more `boolean`
  - background `boolean`