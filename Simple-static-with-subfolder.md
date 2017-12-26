### Firstly, [read this](https://github.com/bastienrobert/middleman-transpath/wiki/Simple-static-page)
Now, your page can be on /hello/i/bastien

## Frontmatter
Not difficult at all, in the page frontmatter, add a new dir list:
```YAML
slug: bastien # The page slug
dir:
  - hello # The first subdirectory slug
  - i # The second subdir slug
```

## Locales files
Go to your locales files, add the missing column to your paths:
```YAML
en:
  titles:
    homepage: "Homepage"
    about: "About"
    bastien: "Bastien"

  paths:    
    # Paths
    homepage: ''
    about: "about"
    hello: "hello"
    i: "i"
```

## That's it !