# Xiaokang Chen (陈小康)

[Homepage](https://charlescxk.github.io/) · [Publications](https://charlescxk.github.io/publications) · [Showcase](https://charlescxk.github.io/showcase)

This repository contains the Jekyll source for my personal website on GitHub Pages. I use it to share my research on multimodal models and computer vision, recent news, and photos.

## Updating the site

| Content | Where to edit |
| --- | --- |
| Bio, contact links, education, experience, and awards | [`_data/profile.yml`](_data/profile.yml) |
| News | Add a Markdown file with a `title` and `date` in [`_news/`](_news/). |
| Projects and papers | Add a Markdown file and cover image under [`_publications/`](_publications/) in the corresponding year. Set `selected: true` to feature it on the homepage. |
| Author names and profile links | [`_data/authors.yml`](_data/authors.yml) |
| Photo galleries | Add photos to [`assets/images/photos/`](assets/images/photos/) and set `show: true` in the corresponding [`_showcase/`](_showcase/) entry. |
| Homepage sections and navigation | [`_data/display.yml`](_data/display.yml) and [`_data/navigation.yml`](_data/navigation.yml) |

The [Janus entry](_publications/2025/janus.md) shows how to group links into separate rows with `links`, `links_2`, and `links_3`. The homepage and publications page use the same [publication template](_includes/widgets/publication_item.html).

## Local preview

With Ruby and Bundler installed, run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve
```

Open [localhost:4000](http://localhost:4000/). Restart the server after editing [`_config.yml`](_config.yml).

## Credits

Based on [academic-homepage](https://github.com/luost26/academic-homepage) by Shitong Luo. See the [MIT license](LICENSE).
