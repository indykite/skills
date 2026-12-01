# IndyKite MCP — Troubleshooting

A symptom-first map. Walk it top-down — earlier rows are cheaper to verify.

## Symptom: `401 Unauthorized` with `.well-known/oauth-protected-resource` body

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| No `Authorization: Bearer` header                     | Inspect the outgoing request.                                                   | Add the header with a valid OAuth access token.                       |
| Bearer token expired or not yet active                | Decode `exp` / `nbf`. Compare with the host clock.                              | Refresh the token; sync clocks.                                       |
| Token Introspect not configured for the project       | Hub UI shows no Token Introspect, or the MCP server config's `token_introspect_id` is wrong. | Create/select the right Token Introspect (`POST /token-introspects`); update the MCP server config. |
| Project's IdPs/scopes not registered in `.well-known` | The metadata returned points clients at the wrong authorization server.        | Contact IndyKite to register the project's IdPs/scopes; confirm `scopes_supported` on the MCP server config. |

## Symptom: every request returns `401` even though a Bearer token is sent

The MCP server checks the token's `iss`/`aud` against the project's bound Token Introspect *before* authoritative introspection, then validates it using the configured AppAgent. A mismatch on either side fails closed.

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Bearer token's `iss`/`aud` does not match the project's bound Token Introspect | Decode `iss`/`aud`; compare with the project's Token Introspect config. | Re-mint the user token with the right issuer/audience, or point the config at the right Token Introspect. |
| AppAgent named by `app_agent_id` lacks the `Authorization` (for `authzen_*`) or `ContXIQ` (for the Knowledge Query tools and `ciq_execute`) API permission - the tool result carries `insufficient API access level for appAgent` | Hub UI, or `GET /configs/v1/application-agents/{id}` and check `api_permissions` on the AppAgent referenced by the MCP server config. | Add the missing value to `api_permissions` (`PUT /configs/v1/application-agents/{id}` with the full list). |
| `app_agent_id` on the MCP server config names the wrong AppAgent (it cannot name a deleted one: deleting a referenced agent is refused with `412`) | `GET /configs/v1/mcp-servers?project_id=<gid>&full_fetch=true`; check `app_agent_id`. | Point the config at the intended AppAgent with a PUT (all four fields). |

## Symptom: `400 Bad Request` with `{"error": "invalid_request", "error_description": "Token in X-IK-Token header …"}`

Only requests that carry the optional `X-IK-Token` delegation token (Agent Gateway in Token Service mode) can hit this. The Bearer token is fine - there is no `WWW-Authenticate` challenge, and re-authenticating the user will not help.

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `… is invalid or expired`: no Token Introspect configuration matches the Token Service issuer + audience, or the token expired | Decode the `X-IK-Token` `iss`/`aud`/`exp`; compare with the project's Token Introspect configurations. | Create one Token Introspect per audience with the Token Service issuer and its public JWK (see the `indykite-agent-gateway` skill); keep `idp.token_ttl` short but long enough for the hop. |
| `… carries a different sub than the subject token` / `… is missing the sub claim` | Compare `sub` of the Bearer token and of the `X-IK-Token`.        | Forward both headers exactly as received from the previous hop. |
| A policy references `$ik_token` but the request has no `X-IK-Token` | The tool result is a denial (`403` / `decision: false`), not a `400`. | Route the call through a gateway in Token Service mode, or drop the `$ik_token` reference. |

## Symptom: server returns `403` or "no policy match" reason

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `subject_id` is not the Bearer token's `sub`          | Compare what the agent passed vs. the token's `sub` claim.                      | Pass `sub` as `subject_id` when the subject is the caller.            |
| `subject_type` is not modeled in policies             | KBAC policies in the Hub.                                                       | Use a type that has matching policies (e.g. `User`, `Person`).        |
| `CAN_X` edge between subject and resource is missing  | Inspect the IKG.                                                                | Capture the missing edge.                                            |
| KBAC policy not published                             | Hub UI shows draft state.                                                       | Publish the policy.                                                   |

## Symptom: `tools/call` returns a JSON-RPC `error`

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Unknown tool name                                     | Compare against `tools/list`.                                                   | Use the exact tool name from `tools/list`.                            |
| A Knowledge Query has no tool                         | The query is not `ACTIVE`, or has no `name` (a query without a name is never a tool), or was created less than about 15 seconds ago. | Activate it or give it a name; list again after a few seconds. Meanwhile the deprecated `ciq_execute` with its GID still runs it. |
| Called through an IndyKite Agent Gateway: a tool missing from `tools/list`, or `403` with JSON-RPC `-31403` `Forbidden: the caller may not use the named tool` | The gateway's capability checks filtered it (its audit record is `DISCOVERY` / `INVOCATION`); calling the server directly lists it. | Model the tool (`external_id` = the tool name) and its `CAN_USE` policy - see the [`indykite-agent-gateway`](../../indykite-agent-gateway/SKILL.md) skill. |
| Called through an IndyKite Agent Gateway with `ibac.enabled`: `403` / `-31403` `Forbidden: the named tool has an invalid mapping` (or `has no mapping`) | The gateway checked the tool's `x-coaz-mappings` because the delegation token carries an intent (audit record `IBAC_USAGE`). | Fix the JSON list after `x-coaz-mappings:` in the query's `description`, or add one; a tool without one is refused only with the gateway's `ibac.capabilities.unmapped: deny`. |
| Called through an IndyKite Agent Gateway with `ibac.enabled`: `403` / `-31403` `Forbidden: the named tool does not match the intent` or `Forbidden: the caller may not access the data the named tool uses` | The gateway matched the tool's `x-coaz-mappings` against the caller's intent (no match, or a call without an argument a mapping reads), or the platform denied an evaluation resolved from them. | See the [`indykite-agent-gateway`](../../indykite-agent-gateway/SKILL.md) skill (troubleshooting, `IBAC_USAGE` / `RESOLVED_EVALUATIONS` records). |
| `arguments` shape wrong (missing required field)      | The error message names the field.                                              | Add the field; cross-check with `references/tools.md`.                |
| Wrong JSON-RPC envelope (`method`, `params` keys)     | Compare the request to the canonical shape.                                     | Use `method: "tools/call"` and put tool input under `params.arguments`. |
| `Mcp-Method` / `Mcp-Name` header missing or not matching the body | Compare the headers with `method` and `params.name`.                | Set `Mcp-Method` to the JSON-RPC method and `Mcp-Name` to the tool name (or resource URI / prompt name); they must match the body. |
| (legacy sessions only) `Mcp-Session-Id` missing       | Inspect headers.                                                                | Re-`initialize` and resend with the new session id — or switch to the stateless protocol. |

## Symptom: `503` `{"error": "service_unavailable", "error_description": "Failed to read the knowledge queries of the project"}`

The server builds the project's tool list from its Knowledge Queries and could not read them. Retry the request.

## Symptom: a Knowledge Query tool (or `ciq_execute`) runs but returns nothing

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Wrong query (deprecated `ciq_execute` only: wrong `id`) | Read `indykite://knowledge-queries/`; compare names and ids.                  | Call the tool named after the intended query, or pass its GID or name as `id`. |
| `input_params` keys do not match the parameters in the query's description | Read the query's parameter description in `indykite://knowledge-queries/`. | Rename the keys; coerce types where needed.                          |
| Query expects values that no longer exist in the IKG  | Run a smaller probe query against the same data.                                | Capture the missing data, or relax the filter values.                 |

## Symptom: `404` "session not found" on a request that should be stateless

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `params._meta` missing, or missing the `io.modelcontextprotocol/protocolVersion` key | Inspect the request body. Without that key the server treats the request as **session-based** and runs the session gate. | Add the full `_meta` object with `"io.modelcontextprotocol/protocolVersion": "2026-07-28"`. `scripts/mcp-call.sh` builds it for you. |
| `_meta` present but protocol version below `2026-07-28` | Check the version string in `_meta`.                                          | Use `2026-07-28` (or a later revision listed by `server/discover`).   |

## Symptom: `400` with JSON-RPC error `-32022` (unsupported protocol version)

The request asked for a protocol revision the server does not support. The error's `data.requested` names what was asked for and `data.supported` lists what is available.

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Typo or future/unknown revision in `_meta` / `Mcp-Protocol-Version` | Compare against `data.supported` in the error, or call `server/discover`. | Send a supported revision, normally `2026-07-28`.                     |
| Request goes through an Agent Gateway (`protocol: mcp`) that forwards only `2025-06-18`, `2025-11-25`, `2026-07-28` | `data.supported` lists exactly those three; the gateway's audit shows `NOT_AUTHORIZED` with `MCP request refused: …`. A missing header is `-32020` instead. | Send `Mcp-Protocol-Version: 2026-07-28` on every request; see the [`indykite-agent-gateway`](../../indykite-agent-gateway/references/troubleshooting.md) troubleshooting. |
| Behind an Agent Gateway: `400` with `-32602` (`Invalid params: tools/call names no tool`), `-32600` (`Invalid Request: …`), `-32700` (`Parse error: …`) or `-32020` (`Header mismatch: Mcp-Name header does not match the tool name in the body`) | The gateway refused the request before the server saw it: its audit shows `NOT_AUTHORIZED` with `MCP request refused: …`, and the message never repeats what was sent. | Put the tool name in `params.name` (resource URI in `params.uri`) as a non-empty string, emit each JSON key once in its canonical spelling, send exactly one UTF-8 JSON-RPC message, and mirror the body exactly in `Mcp-Method` / `Mcp-Name`. `scripts/mcp-call.sh` does all of this. |

## Symptom (legacy sessions): every call after `initialize` is rejected

Only applies to session-based clients (protocol revisions before `2026-07-28`). Stateless requests cannot hit these — switching to the stateless protocol removes this failure class entirely.

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| `Mcp-Session-Id` not captured from `initialize` response | Look at the *response headers*, not just the body.                            | Use `curl -i` or read `response.headers["Mcp-Session-Id"]`.           |
| Session id reused across processes after restart      | Each process must initialize.                                                   | Re-initialize on startup.                                             |
| Stale `Mcp-Session-Id` sent alongside a `2026-07-28` `_meta` | Not an error: the `_meta` wins and the header is ignored.                 | Drop the header; the request is handled statelessly.                  |

## Symptom: MCP server simply refuses to accept requests for a project

| Likely cause                                          | How to verify                                                                  | Fix                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------|----------------------------------------------------------------------|
| No MCP server configuration exists for the project, or it was deleted | A request with a Bearer token gets `403` `{"error": "forbidden", "error_description": "MCP server is not enabled for this project"}` (without a Bearer token it is still `401`). `GET /configs/v1/mcp-servers?project_id=<gid>&full_fetch=true`, or check the Hub. | Create one (`POST /configs/v1/mcp-servers`); see `configuration.md`. A project holds at most one: a second `POST` is `409` `mcp server already exists in project`. |
| Configuration exists but `enabled: false`             | Same `403` body; the list shows `enabled: false` (only with `full_fetch=true` - without it `enabled`, `app_agent_id`, `token_introspect_id` and `scopes_supported` come back empty). | `PUT /configs/v1/mcp-servers/{id}` with `enabled: true` **and** the other three fields - there is no PATCH, a PUT replaces the configuration, so `app_agent_id`, `token_introspect_id` and `scopes_supported` are required again (an unknown agent or introspect ID is `422`). |
| Deleting the AppAgent the configuration references fails | `DELETE /configs/v1/application-agents/{id}` answers `412` `cannot be deleted because an app agent is still referenced by one or more MCP server configs`. | Point the configuration at another agent (PUT) or delete the configuration first. |

## Useful one-liners

```bash
# Show the claims the tables above compare - issuer, audience, subject, validity, scope.
# Only these claims are printed, never the token itself.
printf '%s' "$BEARER_TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq '{iss, aud, sub, exp, nbf, scope}'

# Fetch the .well-known protected-resource doc for a project
curl -s -i "$MCP_URL/mcp/v1/$PROJECT_GID" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Protocol-Version: 2026-07-28" -H "Mcp-Method: tools/list" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
# (no Bearer header forces 401 + metadata)

# What protocol revisions does this endpoint speak?
curl -s "$MCP_URL/mcp/v1/$PROJECT_GID" \
  -H "Authorization: Bearer $BEARER_TOKEN" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Protocol-Version: 2026-07-28" -H "Mcp-Method: server/discover" \
  -d '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'

# List tools (stateless — no session needed)
curl -s "$MCP_URL/mcp/v1/$PROJECT_GID" \
  -H "Authorization: Bearer $BEARER_TOKEN" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Protocol-Version: 2026-07-28" -H "Mcp-Method: tools/list" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
# (responses may be SSE: the JSON-RPC message is on the `data:` line)
```
