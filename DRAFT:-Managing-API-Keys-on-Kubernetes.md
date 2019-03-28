----------------
| DRAFT |
----------------



## Problem:
The runtime supports the following APIs for CRUD operations on API keys. 

```http
# admin keys
GET  /admin/host/keys
GET  /admin/host/keys/{key}
PUT  /admin/host/keys/{key}
POST /admin/host/keys/{key}

# per-function keys
GET  /admin/functions/{function}/keys
GET  /admin/functions/{function}/keys/{key}
PUT  /admin/functions/{function}/keys/{key}
POST /admin/functions/{function}/keys/{key}
```

#### Supported persistence options:

- `blob` store as blobs on an Azure Storage Account
- `files` store as json files on disk.


## Proposal:

1) Support `kubernetes-secrets` persistence option
2) If option is set to `kubernetes-secrets`, Require `KUBERNETES_SECRETS_REF` env var with `namespaces/{namespace}/secrets/{collection}`

