These are the steps to follow to create a new Medicamentalia article:

* Create the article `.md` file in `_article/investigation/` folder. These file needs an unique `ref` attribute.
* Add article to investigation menu by adding its `ref` attribute to `_data/nav.yml`.
* Add article to home page by adding its `ref` attribute to `_data/home.yml` at the desired position & setting its columns size.
* We need to run `gulp jekyll-build-production` in order to make this changes visibles.