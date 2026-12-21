# cartagogit.github.io

The portfolio is published from the `gh-pages` branch of this repository.

The `main` branch no longer carries a site and no longer carries a workflow:
the workflow that used to live here deployed the old static site with
`actions/deploy-pages`, and every push to `main` took the publication away from
`gh-pages` and replaced the live portfolio with that old site.

**The live portfolio is https://cartagogit.github.io/ and it is published only
by the `portfolio-release` workflow of `CartagoGit/portfolio`, from a release
tag.**

Do not add a Pages workflow to this branch. Do not push a site here.
