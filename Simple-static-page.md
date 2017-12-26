## i18n
See the [documentation](https://middlemanapp.com/advanced/localization/)

## Locale file
In locales/, you can add locales files. You should name it as the locale you want to use (en for english, fr for french). In each locale file, these lines are **NEEDED**.

```YAML
en:
  titles:
    homepage: "Homepage"
    about: "About"

  paths:    
    # Paths
    homepage: ''
    about: "about"
```

It's really simple to understand. In titles, you store the title of your page associated with a key: "slug". Then, you store the path you want to access it (the real slug), so for example for homepage we want '/' so we don't set anything. For About, we want /about.

## Frontmatter
In the top of the page, you can add [frontmatter](https://middlemanapp.com/basics/frontmatter/).
You should add this, here, for example, for the about page:
```YAML
---
slug: about
---
```
So now, middleman-transpath is able to link the about page with all the translations you set in the locales.


## That's it !