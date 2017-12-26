## Firstly, [read this](https://github.com/bastienrobert/middleman-transpath/wiki/Simple-static-with-subfolder)
Okay, here is a really difficult part.

## Proxy configuration
Middleman has a doc about it: [documentation link](https://middlemanapp.com/advanced/dynamic-pages/)

This is a proxy:
```RUBY
data.projects.each do |project|
  proxy "/projets/#{project.fr.slug}/index.html", "templates/project.html", :locals => { :project => project }, :locale => :fr, :ignore => true, :data => { :slug => project.fr.slug }
  proxy "en/projects/#{project.en.slug}/index.html", "templates/project.html", :locals => { :project => project }, :locale => :en, :ignore => true, :data => { :slug => project.en.slug }
end
```
What does it means?  For each "project" in the datafile projects.yml (stored in data/), it'll generate pages with the following property, firstly using :fr locale, secondly using :en locale.
- The template used is stored in /source/templates/project.html.erb
- It imports "project" as locale (the array stored in projects.yml)
- It use a specify locale to translate the page in the specified language
- It ignore the template for the sitemap
- It send project.A_LOCALE.slug as data (data is like the frontmatter)

## Now, how data works?
Here are the needed lines, you can add whatever you want behind. Each thing you add to a locale, you'll need to add for others too.
```YAML
- fr:
    name: Premier projet
    slug: premier-projet
  en:
    name: First Project
    slug: first-project
- fr:
    name: Second projet
    slug: second-projet
    new-thing: Génial, une nouvelle chose
  en:
    name: Second Project
    slug: second-project
    new-thing: Wow, it's a new thing
```

## And the template?
The template, you remember? Stored in source/templates/project.html.erb
Yes, the template need a frontmatter!
```YAML
---
dynamic:
  enable: true # We enable dynamic page
  data: project # The data we want to use for the following config is project
  name: name # We want the project.name as title of the page
  slug: slug # We want the project.slug as slug of the page
dir:
  - projects # Each page will be stored as /projects/project.slug, like /projects/first-project (en) and /projects/premier-projet (fr)
---
```
