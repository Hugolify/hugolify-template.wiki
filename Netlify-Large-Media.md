> Warning: Netlify LM doesn’t support webp

## Git Attributes
create .gitattributes
```
assets/images/upload/** filter=lfs diff=lfs merge=lfs -text
```

## Large Media setup

1/ Login to Netlify:
```
netlify login
```

2/ Link your local repository to your site on Netlify:
```
netlify link
```

3/ Run the following command for Large Media:
```
netlify lm:setup
```