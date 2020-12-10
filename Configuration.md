### mkdocs.yml

This is a default mkdocs.yml:

```
site_name: My Docs
```

You can get a list of your pages
```
cd repo.wiki.git
ls > pages.txt
```

Final result:

```
# Project information
site_name: 'readthedocs documentation'
site_description: 'readthedocs documentation'
site_author: 'AnthonyBlackham'
site_url: 'https://anthonyblackham.com/readthedocs'

# Repository
repo_name: 'readthedocs'
repo_url: 'https://github.com/anthonyblackham/readthedocs'

# Copyright
copyright: 'Copyright &copy; 2020 Anthony Blackham'

# Configuration
theme:
  name: 'readthedocs'
  language: 'en'
  logo: 'images/logo.svg'
  favicon: 'images/logo.png'
  palette:
    primary: 'light blue'
    accent: 'light green'

# Customisation
extra:
  social:
    - type: 'github'
      link: 'https://github.com/anthonyblackham/readthedocs'

# Pages
pages:
- Home: index.md
- Installation: Installation.md
- Getting Started: Getting-Started.md
- Deploy: Deploy.md
```