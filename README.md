# Give - Double the Donation Integration

Double the Donation is a popular employer matching service. This add-on provides an integration between GiveWP and their system.

## Installation

1. `composer install`
2. `npm install`
3. `npm run dev`

## Development

### Changelog entries

A pull request that changes how the plugin behaves adds a changelog entry. From the root of the plugin:

```bash
npx @stellarwp/changelogger add
```

The command asks for the significance (`patch`, `minor` or `major`), the type, the text of the entry and a file name, which defaults to the branch name. It writes a YAML file with that name into `changelog/`. Commit that file with the change.

* The types this plugin uses are `feature`, `enhancement`, `tweak`, `fix` and `security`.
* The text is one sentence about what changed for the person who uses the plugin.
* A change with no effect on how the plugin behaves (tests, docs, CI) needs no entry.

`npx @stellarwp/changelogger validate` checks the files in `changelog/`.

The changelog in `readme.txt` is not edited by hand. The entries in `changelog/` are written into it when a release is prepared. `CHANGELOG.md` is not used by the release workflows.

### Docblocks

New or changed code is tagged `@since TBD`. `TBD` becomes the version number when a release is prepared.

### Releases

Three workflows prepare, build and deploy a release: [`release-prep.yml`](.github/workflows/release-prep.yml), [`zip.yml`](.github/workflows/zip.yml) and [`release.yml`](.github/workflows/release.yml). Each one can be run by hand with `gh workflow run`, and the NX1 release dashboard starts them for the steps of a release. The comment at the top of each file says what it does and gives the command.

`release.yml` deploys to WordPress.org. [`deploy-on-github-release.yml`](.github/workflows/deploy-on-github-release.yml) deploys a release that was published by hand on GitHub's Releases page. Both deploy to the same WordPress.org SVN repository, so they share one concurrency group and run one at a time.
