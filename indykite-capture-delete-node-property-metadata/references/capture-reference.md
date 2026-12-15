# Capture API - property metadata delete reference

Request/response shapes for the batch property-metadata delete endpoint, per the [public OpenAPI specification](https://openapi.indykite.com/).

## Endpoint

```text
POST <API_URL>/capture/v1/nodes/properties/metadata/delete
```

`<API_URL>` is the regional IndyKite API base (`https://eu.api.indykite.com` or `https://us.api.indykite.com`). The request authenticates the calling application via its AppAgent credentials ([Credentials guide](https://developer.indykite.com/guides/guide-credentials)); the skill's helper script sets the headers from environment variables.

## Request body

```json
{ "nodes": [ <entry>, … ] }
```

`nodes` is required, 1-250 items per request.

### Entry

| Field             | Required | Constraints | Meaning |
|-------------------|----------|-------------|---------|
| `external_id`     | yes      | 1-256 chars | The node's caller-owned identifier. |
| `type`            | yes      | 2-64 chars  | The node's type. |
| `property_type`   | yes      | string      | The single property whose metadata is removed. One entry per property. |
| `metadata_fields` | yes      | 1-250 items | Names of the metadata fields to remove. |
| `location`        | no       | 2-32 chars  | Composite IKG only: the node's logical location (an `alias_mapping` key). |

### Metadata fields

A property's `metadata` object (set at upsert) carries these fields:

| Field             | Type    | Meaning |
|-------------------|---------|---------|
| `source`          | string  | Where the value came from. |
| `assurance_level` | integer | `1`, `2`, or `3`. |
| `verified_time`   | string  | RFC 3339 timestamp. |
| `custom_metadata` | object  | Free-form key/value provenance. |

The property value itself is untouched; to remove the property, use [`indykite-capture-delete-node-properties`](../../indykite-capture-delete-node-properties/SKILL.md).

## Response

`200 OK` - one result per entry, in request order:

```json
{ "results": [ { "id": "gid:…" } ] }
```

On a composite IKG, a request in which at least one node carries a `location` is answered instead with one key per location and the GIDs found there: `{"east": ["gid:…"], "global": ["gid:…"]}`; a location of the request where nothing was found is still listed, with an empty list. A request whose items are in more than one database is not atomic but is idempotent: if it fails, send the same request again.

## Error semantics

| HTTP code | When | Likely fix |
|-----------|------|------------|
| `400 Bad Request` | Malformed body: not valid JSON (a `message` only), or a field of the wrong JSON type (`errors: ["invalid field <path>"]`). | Fix the body. |
| `422 Unprocessable Entity` + `errors[]` | A field breaks a rule; `errors[]` has one entry per problem: `missing field <path>` (a missing required field), or `invalid field <path>: …` (empty `metadata_fields`, batch size out of 1-250, a name that breaks a naming rule - node `type` PascalCase letters only, property names 2-128 letters, digits and underscores not starting with a digit; a naming failure reads `does not match regex "…"`). | Fix the listed fields. |
| `401 Unauthorized` | Invalid AppAgent credentials. | Refresh the AppAgent credentials. |
| `422 Unprocessable Entity` | Well-formed but unprocessable - e.g. unknown `location`, or `location` without a composite database. | Match `location` to an `alias_mapping` key, or drop it. |
| `404 Not Found` + `{"message": "knowledge graph not found for this project"}` | The project has no knowledge graph to write to: it was deleted, or it has not finished provisioning yet. The request itself is fine. | Check the project in the Hub or via `GET /configs/v1/projects/{id}`. If it is still provisioning, wait for it to complete and resend. If the graph was deleted, waiting will not help: provision a project again (and point the AppAgent credential at it) before re-ingesting. |
| `503 Service Unavailable` + `{"message": "Unable to verify the AppAgent credential token, retry the request"}` | The credential could not be checked right now (transient); it was not judged. | Retry the same request with the same credential, with backoff. |
| `503 Service Unavailable` (other) | The graph backend could not answer right now. Nothing is wrong with the request. | Retry with backoff. Batches are idempotent, so resending the same payload is safe. |
| `500` + `{"message": "Unable to verify the AppAgent credential token"}` | Non-transient failure of the credential check; the credential was not judged. | Report the request's trace to IndyKite support; the credential itself was not judged. |
| `500` (other) | Server-side issue. | Retry with backoff; escalate if persistent. |

## Sibling endpoints

- `/capture/v1/nodes` - set or update metadata by re-upserting the property ([`indykite-capture-upsert-nodes`](../../indykite-capture-upsert-nodes/SKILL.md))
- `/capture/v1/nodes/properties/delete` - remove the property itself ([`indykite-capture-delete-node-properties`](../../indykite-capture-delete-node-properties/SKILL.md))
- `/capture/v1/nodes/delete` - remove whole nodes ([`indykite-capture-delete-nodes`](../../indykite-capture-delete-nodes/SKILL.md))
