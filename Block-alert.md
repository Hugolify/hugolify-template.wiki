Displays an alert message with different statutes 

## Frontmatter
```yml
blocks:
  - type: alert
    text:
    state: ["light", "warning", "danger"]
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
