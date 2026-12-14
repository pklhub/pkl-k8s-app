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

## Expose an application through Gateway API routes

Applications can render Gateway API `HTTPRoute` and `GRPCRoute` resources. The resource types come from [`pkl-pantry/k8s.networking.gateway`](https://pkl-lang.org/package-docs/pkg.pkl-lang.org/pkl-pantry/k8s.networking.gateway/current/index.html); this package adds a short form with defaults. Nothing is rendered unless `httpRoutes` or `grpcRoutes` is set.

```pkl
amends "@k8s-app/SpringApplication.pkl"

applicationName = "example-app"

routeParentRefs {
  ["internal"] { name = "gateway-internal"; namespace = "gateway-system"; sectionName = "http" }
  ["external"] { name = "gateway-external"; namespace = "gateway-system"; sectionName = "https" }
}
routeParentRefDefault = "internal"
routeHostnames { "example-app.example.com" }

httpRoutes {
  // example-app-internal: PathPrefix "/" -> Service example-app, port "http"
  ["root"] {}
  // example-app-external-api
  ["api"] {
    parentRef = "external"
    hostnames { "api.example.com" }
    path { value = "/api" }
    timeouts { request = "30s" }
  }
}

grpcRoutes {
  ["root"] {
    grpcMatch { service = "com.example.UserService" }
  }
}
```

- Route names: key `root` renders as `<applicationName>-<parentRef>`, other keys as `<applicationName>-<parentRef>-<key>`.
- `parentRef` defaults to `routeParentRefDefault`; `hostnames` default to `routeHostnames`.
- A route is either the short form (`path`, `backend`, `timeouts`, `filters` for one rule) or `rules` for several, not both.
- `path` defaults to `PathPrefix` on `/`. `backend` defaults to the application's Service and its `http` port (`grpc` for gRPC routes). Set `noBackend = true` for filter-only rules such as redirects.
- `filters` take the Gateway API filter types as they are.
- `backendTrafficPolicy` (Envoy Gateway) renders a `BackendTrafficPolicy` named `<route name>-backend-traffic` that targets only that route. Leave `targetRef`, `targetRefs` and `targetSelectors` unset. The module `gateway/envoy/BackendTrafficPolicy.pkl` is generated from the Envoy Gateway v1.9.0 CRD with `pkl-pantry/k8s.contrib.crd`.

```pkl
httpRoutes {
  ["root"] {
    backendTrafficPolicy {
      retry { numRetries = 3 }
      timeout { http { requestTimeout = "10s" } }
    }
  }
}
```

## Read SOPS files

Register [pkl-reader-sops](https://github.com/pklhub/pkl-reader-sops) when evaluating modules that use the package's SOPS helpers. For example, import `@k8s-app/vals.pkl` and use `vals.sops.string("secrets.yaml", "db/password")`.

```sh
pkl eval app.pkl --external-resource-reader sops=pkl-reader-sops
```

## Build and release

Run `pkl project resolve` and `pkl project package`. Pushing a version tag publishes the Pkl package metadata, ZIP archive, and SHA-256 checksums to GitHub Releases.
