# pkl-k8s-app

Pkl modules for generating Kubernetes deployments, services, configuration, and secrets for Spring, frontend, and generic applications.

## Use the package

Choose a tag from [GitHub Releases](https://github.com/pklhub/pkl-k8s-app/releases). For a release tagged `v0.25.0`, add this dependency to your `PklProject`.

```pkl
amends "pkl:Project"

dependencies {
  ["k8s-app"] {
    uri = "package://github.com/pklhub/pkl-k8s-app/releases/download/v0.25.0/pkl-k8s-app@0.25.0"
  }
}
```

Use the package in `app.pkl`.

```pkl
amends "@k8s-app/SpringApplication.pkl"

applicationName = "example-app"
```

Run `pkl project resolve` and then `pkl eval app.pkl`. The Argo CD module defaults to a config management plugin named `pkl`. Set `config.pluginName` if your installation uses another name.

## Read SOPS files

Register [pkl-reader-sops](https://github.com/pklhub/pkl-reader-sops) when evaluating modules that use the package's SOPS helpers. For example, import `@k8s-app/vals.pkl` and use `vals.sops.string("secrets.yaml", "db/password")`.

```sh
pkl eval app.pkl --external-resource-reader sops=pkl-reader-sops
```

## Build and release

Run `pkl project resolve` and `pkl project package`. Pushing a version tag publishes the Pkl package and checksums to GitHub Releases and stores the same files in GitHub Packages as an OCI artifact.

To download the OCI artifact, use ORAS and the version without the leading `v`.

```sh
oras pull ghcr.io/pklhub/pkl-k8s-app:0.25.0
```
