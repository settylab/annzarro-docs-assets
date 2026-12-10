# annzarro-docs-assets

Screenshots and figures of the [AnnZarro](https://github.com/settylab/annzarro) documentation, kept out of the main
repository so that cloning it stays small. Nothing here ships in the `annzarro` wheel or sdist.

The files sit under the same relative paths they have in the docs tree:

    docs/_static/screens/**    screenshots of the app (user guide, tutorials, paper pages)
    docs/_static/figures/**    figures (architecture, chunk sweep, slot map, paper figures)

## How the docs use it

The main repository pins one commit of this repository in `docs/assets.lock`. `python scripts/docs_assets.py` fetches that
commit and puts these two folders into the docs tree; Read the Docs runs it before every build, and so should anything
else that builds the docs. Because the commit is pinned, every tag's docs build reproducibly.

## Updating a screenshot

1. Retake it with the tool under `docs/_tools/` of the main repository (it writes into `docs/_static/screens/`).
2. Copy the changed files into a clone of this repository under the same relative path, commit, and push to `main`.
   Never force-push: a pinned commit must stay reachable.
3. In the main repository put the new full commit SHA into `docs/assets.lock`, and commit that with the page change.
