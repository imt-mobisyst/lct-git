# lct-git

Lecture on Version Control, git and GitHub, published with [MkDocs](https://www.mkdocs.org/) on <https://imt-mobisyst.github.io/lct-git/>.

It is a port to MkDocs of the former GitBook lecture <https://github.com/ceri-num/git>.

## Structure

- `mkdocs.yml`: site configuration and navigation
- `docs/`: the lecture pages (markdown)
- `docs/imgs/`: diagrams (`.svg` exports and their `.excalidraw` sources, editable on <https://excalidraw.com>)
- `bin/docs-deploy.sh`: build and deploy the site into the [imt-mobisyst-site](https://github.com/imt-mobisyst/imt-mobisyst.github.io) repository

## Test locally

```sh
python3 -m venv ~/.venv/mkdocs
~/.venv/mkdocs/bin/pip install mkdocs
~/.venv/mkdocs/bin/mkdocs serve      # then open http://127.0.0.1:8000
```

## Deploy

`bin/docs-deploy.sh` builds the site and pushes it into `../imt-mobisyst-site/lct-git` (see `bin/default-config.toml`, copied as `config.toml` on first run).
It requires the `toml` command, as the deployment of `lct-mobile-robot`.
