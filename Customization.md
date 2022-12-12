To replace or add style, structure, content…

## SASS
A `_variables` file in the abstracts folder allows to add bootstrap variables.
[Available list on Github](https://github.com/twbs/bootstrap/blob/v5.2.2/scss/_variables.scss)

### File override
The sass files override is possible by keeping the same tree structure and allows to overwrite the style of the theme to replace it with a specific style.

Example :
```
abstract
  _variables.sass
components
  sections
    _author.sass
main.sass
```

### File merge
The SASS files merge allows you to add style to that of the theme. To merge SASS files, it is necessary to reproduce the same tree structure in a folder called `site` and to indicate the files in main.sass.

Example :
```
site
  components
    sections
      _author.sass
main.sass
```

## HTML
The HTML files override is possible by keeping the same tree structure.

Example :
```
layout
  partial
    posts
      item.html
```

## Netlify CMS
3 settings files are available to customize admin. See originals settings files here:
```
static1
  admin
    app
      settings
        available-blocks.js
        available-collections.js
        available-sections.js
```

The javascript files override is possible by keeping the same tree structure in `static2` folder.
```
static2
  admin
    app
      settings
        available-blocks.js
        available-collections.js
        available-sections.js
```

You could add some specifics blocks.
```
static2
  admin
    app
      blocks
        …
```

Or specifics collections.
```
static2
  admin
    app
      content
        …
```
