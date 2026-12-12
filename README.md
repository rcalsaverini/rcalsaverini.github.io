# Personal website

Source of Rafael S. Calsaverini's personal website, technical blog and academic publication index.

**Maturity: Experimental (paused; deployment currently reported unavailable).** The repository preserves the site content, but the published website is not currently working.

## Content

- [Technical articles](content/blog/): programming languages, statistics, machine learning and music theory.
- [Publications](content/publications/): academic work.
- [Résumé](content/resume.md): professional profile source.

## Development

The [Hugo configuration](config.toml) uses the simple-blog theme. The existing [GitHub Pages workflow](.github/workflows/hugo.yml) pins Hugo Extended 0.123.0 and initializes submodules.

To investigate the site locally, install a compatible Hugo Extended version, initialize submodules with `git submodule update --init --recursive`, and try `hugo server`. Check theme availability and workflow logs if the build fails. These instructions have not been executed for this revision; fixing the deployment is separate work.
