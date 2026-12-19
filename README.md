# timdesilva.me

Personal website, built with Jekyll and hosted on GitHub Pages. Pushing to `main` publishes the site.

## Where things live

- `_pages/`: Home (`about.html`), Research, Discussions, Racing
- `_data/papers.yml`: every paper on the Research page (titles, coauthors, status, links, abstracts)
- `_data/discussions.yml`: the Discussions page
- `_data/contact.yml` and `_data/navigation.yml`: home page links and the top menu
- `_layouts/default.html`, `_includes/paper.html`, `assets/css/main.css`: page template, paper template, styling
- `files/`: PDFs (papers, slides, discussions, CV)

## Local preview

One-time setup (uses Homebrew's Ruby 3.3, which matches GitHub Pages):

```bash
brew install ruby@3.3
export PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH
bundle config set --local path vendor/bundle
bundle install
```

Then run `bundle exec jekyll serve` (with the same `PATH`) and open http://localhost:4000.
