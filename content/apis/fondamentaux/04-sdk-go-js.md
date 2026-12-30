---
title: SDK Go et JavaScript
docs:
  Scaleway Go software development kit (SDK): https://www.scaleway.com/en/docs/scaleway-sdk/go-sdk/
  Scaleway JS software development kit (SDK): https://www.scaleway.com/en/docs/scaleway-sdk/js-sdk/
  Dépôt scaleway-sdk-go: https://github.com/scaleway/scaleway-sdk-go
  Dépôt scaleway-sdk-js: https://github.com/scaleway/scaleway-sdk-js
---

## Go

`go get github.com/scaleway/scaleway-sdk-go` ([dépôt](https://github.com/scaleway/scaleway-sdk-go)). Il sert de base au
[CLI](#cli-scw) et au [provider Terraform](#terraform).

```go
client, err := scw.NewClient(
    scw.WithEnv(),                          // variables SCW_*
    scw.WithDefaultRegion(scw.RegionFrPar),
)
if err != nil {
    return err
}
api := instance.NewAPI(client)

// toutes les pages, sur plusieurs zones en un appel
resp, err := api.ListServers(&instance.ListServersRequest{},
    scw.WithZones(scw.ZoneFrPar1, scw.ZoneFrPar2),
    scw.WithAllPages(),
    scw.WithContext(ctx),                   // annulation et délai maximal
)
```

| Besoin | Moyen |
|---|---|
| Configuration | `scw.LoadConfig()`, puis `scw.WithProfile(profil)` |
| Toutes les pages | `scw.WithAllPages()` |
| Plusieurs zones ou régions | `scw.WithZones(...)`, `scw.WithRegions(...)` |
| Attendre un état | `api.WaitForServer(&instance.WaitForServerRequest{...})` |

Les erreurs sont typées : `ResourceNotFoundError`, `QuotasExceededError`, `OutOfStockError`,
`PermissionsDeniedError`, `TransientStateError`, `ResourceLockedError`.

```go
var absent *scw.ResourceNotFoundError
if errors.As(err, &absent) {
    // la ressource n'existe pas dans cette zone
}
```

## JavaScript et TypeScript

`npm install @scaleway/sdk @scaleway/configuration-loader` ([dépôt](https://github.com/scaleway/scaleway-sdk-js)).

```typescript
import { Registry, createClient } from '@scaleway/sdk'
import { loadProfileFromConfigurationFile } from '@scaleway/configuration-loader'

const client = createClient(loadProfileFromConfigurationFile())
const api = new Registry.v1.API(client)

const premiere = await api.listNamespaces()        // première page
const tout = await api.listNamespaces().all()      // toutes les pages
for await (const page of api.listNamespaces()) { } // page par page
```

Les erreurs sont typées dans `Errors` (par exemple `Errors.PermissionsDeniedError`).
