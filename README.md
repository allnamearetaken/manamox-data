# Manamox data

Daily card and price packs for the Manamox app, built from Scryfall bulk data. See the data-latest release.

## Daily build

The **Data packs** workflow (`.github/workflows/data-packs.yml`) runs here every day at 11:23 UTC.
It checks out the app repository's `tools/datapack` and publishes to this repository's
`data-latest` release with the workflow's own token. It needs one secret:

- `MANAMOX_SOURCE_TOKEN`: a fine-grained personal access token with access to the app repository
  only and the **Contents: Read** permission.
