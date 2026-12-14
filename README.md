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

## Expose an application with a Gateway API HTTPRoute

Every application module has an optional `httpRoute` field (a Gateway API `gateway.networking.k8s.io/v1` `HTTPRoute`, typed by `HTTPRoute.pkl`). It is not set by default, so applications that do not use it render exactly as before. When set, the route is rendered next to the other resources. The k8s Pkl package has no Gateway API types, so `HTTPRoute.pkl` defines a minimal subset: `parentRefs`, `hostnames`, and `rules` with `matches`, `filters`, `backendRefs` and `timeouts`.

```pkl
amends "@k8s-app/SpringApplication.pkl"

applicationName = "example-app"

httpRoute {
  metadata {
    name = applicationName
  }
  spec {
    parentRefs {
      new {
        name = "example-gateway"
        namespace = "gateway-system"
      }
    }
    hostnames {
      "app.example.com"
    }
    rules {
      new {
        matches {
          new {
            path {
              value = "/"
            }
          }
        }
        backendRefs {
          new {
            name = applicationName
            port = 8080
          }
        }
      }
    }
  }
}
```

`parentRefs` default to `group = "gateway.networking.k8s.io"` and `kind = "Gateway"`, `matches[].path` defaults to a `PathPrefix` match on `/`, and `backendRefs` default to `kind = "Service"`.

## Read SOPS files

Register [pkl-reader-sops](https://github.com/pklhub/pkl-reader-sops) when evaluating modules that use the package's SOPS helpers. For example, import `@k8s-app/vals.pkl` and use `vals.sops.string("secrets.yaml", "db/password")`.

```sh
pkl eval app.pkl --external-resource-reader sops=pkl-reader-sops
```

## Build and release

Run `pkl project resolve` and `pkl project package`. Pushing a version tag publishes the Pkl package metadata, ZIP archive, and SHA-256 checksums to GitHub Releases.
