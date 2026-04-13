# CICD itch.io deploy

Reusable GitHub Actions workflow to build a Unity project with GameCI and publish the generated builds to itch.io with Butler.

This repository extracts the pipeline already used in `whatswrong` and turns it into something you can reference online from other repositories.

## What this workflow does

- Builds the Unity project in matrix mode.
- Publishes WebGL, Windows and Linux builds to separate itch.io channels.
- Uses Unity cache for faster rebuilds.
- Generates a version number based on the date and commit SHA.
- Fails early if required secrets or project paths are missing.

## Files

- [`.github/workflows/unity-itch-deploy.yml`](.github/workflows/unity-itch-deploy.yml): reusable workflow to call from another repository.

## Required GitHub secrets

Add these secrets in the repository that will call the workflow:

- `UNITY_LICENSE`
- `UNITY_EMAIL`
- `UNITY_PASSWORD`
- `ITCH_USERNAME`
- `ITCH_GAME`
- `BUTLER_API_KEY`

## How to use it from another repository

Create a workflow in your Unity repository like this:

```yaml
name: Deploy Unity build to itch.io

on:
  push:
    branches:
      - main

jobs:
  deploy:
    uses: TortelloSte/CICD-itchio-deploy/.github/workflows/unity-itch-deploy.yml@main
    with:
      unity-project-path: whatswrong
      build-name: whatswrong
      platforms: >-
        [{"targetPlatform":"WebGL","itchChannel":"web"},{"targetPlatform":"StandaloneWindows64","itchChannel":"windows"},{"targetPlatform":"StandaloneLinux64","itchChannel":"linux"}]
    secrets:
      UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
      UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
      UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
      ITCH_USERNAME: ${{ secrets.ITCH_USERNAME }}
      ITCH_GAME: ${{ secrets.ITCH_GAME }}
      BUTLER_API_KEY: ${{ secrets.BUTLER_API_KEY }}
```

## Inputs

- `unity-project-path`: path to the Unity project folder inside the caller repository.
- `build-name`: build name passed to `game-ci/unity-builder`.
- `platforms`: JSON array with `targetPlatform` and `itchChannel`.

Default matrix used in the original pipeline:

```json
[
  { "targetPlatform": "WebGL", "itchChannel": "web" },
  { "targetPlatform": "StandaloneWindows64", "itchChannel": "windows" },
  { "targetPlatform": "StandaloneLinux64", "itchChannel": "linux" }
]
```

## Notes

- The caller repository must contain the Unity project at the path passed to `unity-project-path`.
- The itch.io game slug is read from `ITCH_GAME`.
- The Butler channel comes from the matrix entry `itchChannel`.
- If you only want WebGL, pass a single JSON item in `platforms`.
- To reference this workflow directly with `uses: owner/repo/.github/workflows/file.yml@ref`, this repository should be public or otherwise accessible to the caller repository.

## Source

This workflow is based on the pipeline already present in the `whatswrong` repository, generalized so it can be reused online from other repositories.
