# Working on this site

Notes for anyone, human or agent, changing this repository.

## Building

The site is built with [Zola](https://www.getzola.org/), 0.23 or newer. There is no other build
step: the styles are plain CSS and the fonts are served from the site itself.

```bash
zola serve   # serves the site at http://127.0.0.1:1111 and reloads on changes
zola build   # builds the production site into public/
```

## Structure

- `zola.toml`: site configuration
- `content/`: the pages; posts are in `content/blog/` and category pages in `content/blog/categories/`
- `templates/`: the Tera templates; `templates/components.html` holds the components usable in Markdown
- `static/`: files copied as they are, including the stylesheet (`assets/css/main.css`), the fonts and `pgp.txt`

## README.txt is signed

`README.txt` is a PGP clearsigned message. Do not edit it, not even its whitespace: any change
breaks the signature. To change the text, write the new message and have the owner sign it again
with `gpg --clearsign`.

## Code blocks in posts

Give the language on the fence, and optionally a file name, which is shown as the block's label:

````markdown
```php,name=Product.php
<?php
```
````

## References in posts

A post lists its references in the front matter, under `[extra]`. Every field but `url` is optional:

```toml
[[extra.references]]
author = "M. Fowler"
title = "ValueObject"
source = "martinfowler.com"
year = "2016"
url = "https://martinfowler.com/bliki/ValueObject.html"
```

In the text, `{{ <ref n={1} /> }}` adds a marker that links to the first reference.
