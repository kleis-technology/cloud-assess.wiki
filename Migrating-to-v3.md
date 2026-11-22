Cloud Assess 3.0.0 replaces the Spring Boot server with `lcaac serve`, the server of
[LCA as Code](https://github.com/kleis-technology/lcaac).
The models and the results are unchanged, but the endpoints and the JSON of the requests and responses change.
The same information is available. See [[Reference]] for a description of the API.

# Endpoints

| Version 2                         | Version 3 |
|-----------------------------------|-----------|
| `POST /compute_resources/assess`  | `POST /compute_resources` |
| `POST /virtual_machines/assess`   | `POST /virtual_machines` |
| `POST /storage_resources/assess`  | `POST /storage_resources` |
| `POST /pools/assess`, with a list of pools | `POST /pools`, with one pool; several pools with `POST /pools/batch` |
| `POST /debug/trace`               | removed; use `lcaac trace` and `lcaac explain` on the command line |
| `GET /health`                     | unchanged |
| `openapi/api.yaml` in the repository | `GET /openapi.json` |

# Requests

The requests keep their fields. In addition
- quantities can also be given as text (`"4 GB"`) or as a number in the default unit (`4`);
  the objects `{"amount": 4.0, "unit": "GB"}` of version 2 are still accepted;
- `total_vcpu`, `total_ram` and `total_storage` are optional: by default, they are the sum over the resources of the request;
- identifiers must be strings;
- for `POST /pools`, the request is `{"period": ..., "id": ..., "meta": ...}`,
  and a list of pools is sent as `{"requests": [...]}` to `POST /pools/batch`.

# Responses

The impacts are grouped by life cycle step, then by indicator, instead of by indicator, then by life cycle step.

Version 2:
```json
{
  "virtual_machines": [
    {
      "period": {"amount": 1.0, "unit": "hour"},
      "request": {"id": "vm-01", "...": "..."},
      "impacts": {
        "GWP": {
          "total": {"amount": 0.128, "unit": "kg CO2-Eq"},
          "per_lc_step": {
            "manufacturing": {"amount": 0.043, "unit": "kg CO2-Eq"},
            "...": "..."
          }
        }
      }
    }
  ]
}
```

Version 3:
```json
{
  "request": {"period": "1 hour"},
  "results": [
    {
      "row": {"id": "vm-01", "...": "..."},
      "outputs": {
        "total": {"GWP": {"amount": 0.128, "unit": "kg CO2-Eq"}},
        "manufacturing": {"GWP": {"amount": 0.043, "unit": "kg CO2-Eq"}},
        "...": "..."
      }
    }
  ]
}
```

That is, `impacts.<indicator>.total` becomes `outputs.total.<indicator>`,
and `impacts.<indicator>.per_lc_step.<step>` becomes `outputs.<step>.<indicator>`.
The list `virtual_machines` (resp. `compute_resources`, `storage_resources`) becomes `results`,
and `request` (the resource) becomes `row`.

# Deployment

- The Helm chart keeps its values, and the inventory is still provided as `inventory.zip`. The probes use `/health`.
- The server does not handle CORS any more (`cors.enabled` and `cors.allowed-origin`): configure CORS at your ingress if needed.
- `docker compose up` serves the swagger ui on [http://localhost/docs/](http://localhost/docs/), behind a proxy.
