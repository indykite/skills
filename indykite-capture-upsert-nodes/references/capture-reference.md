# Capture API - node upsert reference

Request/response shapes for the batch node upsert endpoint, per the [public OpenAPI specification](https://openapi.indykite.com/).

## Endpoint

```text
POST <API_URL>/capture/v1/nodes
```

`<API_URL>` is the regional IndyKite API base (`https://eu.api.indykite.com` or `https://us.api.indykite.com`). The request authenticates the calling application via its AppAgent credentials ([Credentials guide](https://developer.indykite.com/guides/guide-credentials)); the skill's helper script sets the headers from environment variables.

## Request body

```json
{ "nodes": [ <node>, … ] }
```

`nodes` is required, 1-250 items per request. Batch larger ingests into multiple requests.

### Node

| Field         | Required | Type    | Constraints | Meaning |
|---------------|----------|---------|-------------|---------|
| `external_id` | yes      | string  | 1-256 chars | Caller-owned identifier. The upsert keys on (`type`, `external_id`) - reposting updates the node. |
| `type`        | yes      | string  | 2-64 chars  | Node type (graph label), PascalCase, letters only (`Person`, `PaymentMethod`). A digit, an underscore or a run of capitals (`Person2`, `payment_method`, `VIN`) is refused. |
| `is_identity` | no       | boolean | -           | `true` marks an identity node (person or other actor). |
| `labels`      | no       | string[] | -          | Additional labels beyond `type`, each PascalCase, letters only, by the same rule as `type`. |
| `location`    | no       | string  | 2-32 chars  | Composite IKG only: logical location to store the node in - must be a key of the project's `alias_mapping`. See [Data Residency guide](https://developer.indykite.com/guides/guide-data-residency). |
| `create_proxy` | no      | boolean | default `false` | Composite IKG only: `true` also writes a proxy of the node (external ID, type and location, no properties) to the global database. Ignored for a node whose `location` is `global` and in a request where no node has a location. |
| `properties`  | no       | array   | -           | Typed property values - below. |

### Property

| Field            | Required | Meaning |
|------------------|----------|---------|
| `type`           | yes      | Property name, e.g. `email`: 2-128 chars, letters, digits and underscores, not starting with a digit. A hyphen, a space or a single character (`given-name`, `e`) is refused. |
| `value`          | no*      | String, integer, float, boolean, or an array of any of those. |
| `external_value` | no*      | A string: the `name` of an [External Data Resolver](https://developer.indykite.com/guides/guide-external-data-resolver) configuration that fetches the value at query time instead of a stored value, e.g. `"external_value": "vehicle-pricing-resolver"`. |
| `metadata`       | no       | Per-property provenance - below. |

\* a property carries `value` or `external_value`.

### Property metadata

| Field             | Type    | Meaning |
|-------------------|---------|---------|
| `source`          | string  | Where the value came from, e.g. `"BRREG"`. |
| `assurance_level` | integer | `1`, `2`, or `3`. |
| `verified_time`   | string  | RFC 3339 timestamp, e.g. `"2026-04-10T06:28:16Z"`. |
| `custom_metadata` | object  | Free-form key/value provenance. |

```json
{
  "type": "name",
  "value": "Millicent Contextsworth",
  "metadata": {
    "assurance_level": 1,
    "source": "Some Source",
    "verified_time": "2026-04-10T06:28:16Z"
  }
}
```

## Location routing (composite IKG)

On a composite-database project (data residency), a node with `location` is stored, with all its properties, in that location's constituent database. It gets a property-less **proxy node** (external ID, type, location) in the global constituent only when it also sets `"create_proxy": true` - ask for one when the node takes part in relationships with nodes of other locations, which live in the global database, and upsert it before those relationships. `__default` is reserved and cannot be used as a location (`422`). A node **without** `location` goes to the default database - the regular, always-safe behavior. A `location` that is not an `alias_mapping` key, or any `location` on a project without a composite database, fails the request. Details: [Data Residency guide](https://developer.indykite.com/guides/guide-data-residency).

## Response

`200 OK` - one result per node, in request order:

```json
{ "results": [ { "id": "gid:…" } ] }
```

On a composite IKG, a request in which at least one node carries a `location` is answered instead with one key per location and the GIDs written there, nodes without a location under `__default` and proxy GIDs under `global` after the GIDs of the global nodes: `{"east": ["gid:…"], "global": ["gid:…"]}`. A request whose items are in more than one database is not atomic but is idempotent: if it fails, send the same request again.

## Error semantics

| HTTP code | When | Likely fix |
|-----------|------|------------|
| `400 Bad Request` | Malformed body: not valid JSON (a `message` only), or a field of the wrong JSON type (`errors: ["invalid field <path>"]`). | Fix the body. |
| `400 Bad Request` + `{"message": "externalValue and value are mutually exclusive"}` | A property carries both `value` and `external_value`. | Send one of the two. |
| `422 Unprocessable Entity` + `errors[]` | A field breaks a rule; `errors[]` has one entry per problem: `missing field <path>` (e.g. no `type`), or `invalid field <path>: …` (batch size out of 1-250, field length out of range, a name that breaks a naming rule - node `type` and labels PascalCase letters only, property names 2-128 letters, digits and underscores not starting with a digit; a naming failure reads `does not match regex "…"`). | Fix the listed fields. |
| `401 Unauthorized` | Invalid AppAgent credentials. | Refresh the AppAgent credentials. |
| `422 Unprocessable Entity` | Well-formed but unprocessable - e.g. unknown `location`, or `location` without a composite database. | Match `location` to an `alias_mapping` key, or drop it. |
| `422 Unprocessable Entity` + `errors: ["missing field nodes[<i>].Node.external_id"]` | A node has no `external_id`; one entry per such node, `<i>` being its position in `nodes`. | Give every node an `external_id`. |
| `404 Not Found` + `{"message": "knowledge graph not found for this project"}` | The project has no knowledge graph to write to: it was deleted, or it has not finished provisioning yet. The request itself is fine. | Check the project in the Hub or via `GET /configs/v1/projects/{id}`. If it is still provisioning, wait for it to complete and resend. If the graph was deleted, waiting will not help: provision a project again (and point the AppAgent credential at it) before re-ingesting. |
| `503 Service Unavailable` + `{"message": "Unable to verify the AppAgent credential token, retry the request"}` | The credential could not be checked right now (transient); it was not judged. | Retry the same request with the same credential, with backoff. |
| `503 Service Unavailable` (other) | The graph backend could not answer right now. Nothing is wrong with the request. | Retry with backoff. Batches are idempotent, so resending the same payload is safe. |
| `500` + `{"message": "Unable to verify the AppAgent credential token"}` | Non-transient failure of the credential check; the credential was not judged. | Report the request's trace to IndyKite support; the credential itself was not judged. |
| `500` (other) | Server-side issue. | Retry with backoff; escalate if persistent. |

## Sibling endpoints

- `/capture/v1/relationships` - connect nodes ([`indykite-capture-upsert-relationships`](../../indykite-capture-upsert-relationships/SKILL.md))
- `/capture/v1/nodes/delete` - remove nodes ([`indykite-capture-delete-nodes`](../../indykite-capture-delete-nodes/SKILL.md))
- `/capture/v1/nodes/properties/delete` - remove properties ([`indykite-capture-delete-node-properties`](../../indykite-capture-delete-node-properties/SKILL.md))
- `/capture/v1/nodes/properties/metadata/delete` - remove property metadata ([`indykite-capture-delete-node-property-metadata`](../../indykite-capture-delete-node-property-metadata/SKILL.md))
