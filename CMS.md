# CMS configuration

## Collections
Create a `available-collections.js` file in `static/admin/app/settings`

```
export const availableCollections = [
    'posts',
    'categories',
    'tags',
    'projects',
    'projects_types',
    'projects_tags',
    'casestudies',
    'publications',
    'persons'
];
```

## Blocks
Create a `available-blocks.js` file in `static/admin/app/settings`

```
export const availableBlocks = [
    'alert',
    'cta',
    'informations',
    'pushes',
    'datas',
    'map',
    'quote',
    'latest',
    'editorial',
    'embed',
    'faq',
    'figure',
    'gallery',
    'chart',
    'images',
    'paragraph',
    'title'
];
```

## i18n

### Locale
Create a `locale.js` file in `static/admin/app/config`
```
export const locale = 'fr';
export default locale;
```

### Multilingual
Create a `available-languages.js` file in `static/admin/app/settings`
```
export const availableLanguages = ['fr', 'en'];
```