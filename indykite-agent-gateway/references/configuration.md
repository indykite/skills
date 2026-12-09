# IAG Configuration Reference

IAG reads one YAML file passed with `--config=<file>`, or a directory of `.yaml` / `.yml` / `.json` / `.toml` files merged in alphabetical order with `--config-dir=<dir>` (the two flags are mutually exclusive), and environment variables. Rules that apply to every key:

- **Environment overrides.** Upper-case the key path, replace dots with underscores, prefix `JARVIS_`: `protected_agent.authentication.client_secret` is `JARVIS_PROTECTED_AGENT_AUTHENTICATION_CLIENT_SECRET`. A variable replaces the file value. `service.port` also honours `PORT`.
- **Lists** set from the environment are split on whitespace: `JARVIS_PROTECTED_AGENT_AUTHENTICATION_AUDIENCES="aud-1 aud-2"`. `authzen.input_params` is the one map: the whole map as JSON in `JARVIS_AUTHZEN_INPUT_PARAMS`.
- **No expansion.** `${VAR}` in the file is a literal string. Put secrets in the file or in `JARVIS_` variables.
- **The `audit` section is the one exception to "everything from the environment".** Audit is enabled by the presence of `audit` in a file; variables cannot create it, only override its values.
- The gateway listens on plain HTTP; terminate TLS in front of it. It calls the IdP and the Token Service with HTTP Basic client authentication and a 10 second timeout, and the IndyKite APIs with a 10 second timeout.

## Sections

| Section                | Purpose                                                                                                |
|------------------------|--------------------------------------------------------------------------------------------------------|
| `service`              | Runtime: `name`, `port`, `base_url` (required), `environment`, `log_level`, `healthcheck_port`.        |
| `identity_provider`    | IdP `base_url` and endpoints, `client_credential_audience`, `client_credential_renew_before`, `openid_configuration_url` (a2a), `issuer` (mcp). Always required. |
| `token_service`        | Optional. The issuer that mints the delegation token instead of the IdP (the IndyKite Token Service, or an IdP that meets the issuer requirements): `base_url`, `exchange_endpoint`, `introspect_endpoint`, `audience`, `client_auth.*`. |
| `protected_agent`      | Target `base_url`, downstream `protocol` (`a2a` default, or `mcp`), `node_type`, client credentials (`authentication.client_id` / `client_secret`), `authentication.audiences`. |
| `a2a`                  | Optional. Agent card cache: `cache_ttl`, `cache_update_after`, `cache_update_after_error`.             |
| `authorization_header` | Optional, with `token_service`: `forward`, `same_user_check`.                                          |
| `ibac`, `intent_agent` | Optional: `ibac.enabled`; a2a mode `intent_agent.base_url` / `audience` / `timeout`; mcp mode `ibac.capabilities.cache_ttl` / `unmapped`. |
| `authzen`              | `base_url`, `action`, `input_params`, `policy_tags`, cache tuning, `capabilities.*` (capability checks). `subject_types` is not read. |
| `contx_iq`             | `base_url`, `app_agent_credentials_token`, `cache_ttl`. `query_id` is ignored; `allowed_workflow_id` stops the gateway. |
| `cors`                 | Optional. `allowed_origins`: the origins a browser may call the token-protected paths from.            |
| `audit`                | Optional. `delivery: webhook` (`http.*`) or `delivery: file` (`file.*`), `async.buffer_size`, `include_prompt`. |

## Service

| Key                        | Default   | Meaning |
|----------------------------|-----------|---------|
| `service.name`             | binary name | Name of this instance, written to every audit record and audit file name. Set it. |
| `service.port`             | `8888`    | Listening port. |
| `service.base_url`         | -         | **Required in both modes.** Public URL of the gateway. In `a2a` mode every interface URL in the agent card the gateway serves is replaced with it, so callers never reach the agent directly. In `mcp` mode the full public URL of the MCP endpoint at the gateway, with its path and without a query, credentials or fragment, e.g. `https://agents.example.com/mcp/v1/gid:AAAA…` (path unencoded, `gid:` not `gid%3A`): the gateway serves MCP on that path only, and its protected resource metadata names it. It is a setting rather than the request's host because, behind an ingress, the scheme and host of a request are not the public ones. |
| `service.healthcheck_port` | `9080`    | Port of `/healthz`, `/readyz` and `/startupz`, probed by the image's `HEALTHCHECK` (`http://localhost:9080/healthz`); change it only together with that probe. |
| `service.environment`      | -         | Free label such as `prod` or `demo`. |
| `service.log_level`        | `info`    | `debug`, `info`, `warn` or `error`; JSON logs on standard output. At `debug` the log shows the chain and the platform answers per request. |

## Identity provider (`identity_provider`, required)

| Key                              | Meaning |
|----------------------------------|---------|
| `base_url`                       | Provider base URL; the endpoints below are joined to it. |
| `introspect_endpoint`            | Token introspection endpoint (RFC 7662). Required with `validation.type: introspection`; optional with `offline`, which uses it only for an opaque token (see [Token validation](#token-validation)). |
| `client_credential_endpoint`     | Token endpoint for the client credentials grant. |
| `exchange_endpoint`              | Token endpoint for the exchange grant (RFC 8693), used when no `token_service` is configured. Usually the same endpoint. |
| `client_credential_audience`     | Optional: the `audience` parameter of the client credentials grant for the protected agent's token, one value. Left out, the grant names no audience. Set it for an IdP that refuses a grant without an audience - Auth0 does: use the identifier of an API registered there, and authorize the application of the agent for that API. The service that does the token exchange reads this token, so with the IndyKite Token Service and a `jwt` matcher for actor tokens, the matcher must name the same audience. The token for the Intent Agent keeps `intent_agent.audience`. |
| `client_credential_renew_before` | Optional, default `10s`: how long before its expiry a kept client credentials token is renewed. `0` takes the default; a negative value is refused at startup. |
| `openid_configuration_url`       | **Required in `a2a` mode**: the OpenID Connect discovery URL of the IdP, the security scheme the served agent card names. |
| `issuer`                         | **Required in `mcp` mode**: the issuer identifier of the IdP, exactly as it appears in its metadata and in the `iss` of its tokens (absolute URL, no query or fragment). Listed in `authorization_servers` of the gateway's protected resource metadata. **Also required with `validation.type: offline`**, where a token is valid only with this `iss`. |
| `validation.type`                | Optional: how the gateway validates a token at the IdP, `introspection` (default) or `offline` (see [Token validation](#token-validation)). |
| `validation.keys`                | Offline only: the public keys of the IdP, each a public JWK in JSON. With keys, nothing is fetched. |
| `validation.jwks_uri`            | Offline only: the absolute `http` or `https` URL of the IdP's key set, not a path joined to `base_url`. Not together with `validation.keys`. With neither, the key set is the one `<issuer>/.well-known/openid-configuration` names. |
| `validation.cache_ttl`           | Offline only, default `1h`: how long the fetched key set and discovery document are kept. |
| `validation.audiences`           | Offline and without `token_service` only: a token must be issued for one of these audiences. Empty takes `protected_agent.authentication.audiences`, and one of the two lists is required. Not allowed with `token_service`, where offline validation checks no audience. |

### Token validation

The gateway validates three kinds of token at the IdP: the user's token at the start of a workflow, the bearer token of a later hop that it passes on, and a delegated token of the IdP that is not a JWT. With `validation.type: introspection` it asks `introspect_endpoint` about each of them (RFC 7662).

With `validation.type: offline` it does not ask the IdP about a JWT. Use it for an IdP without an introspection endpoint, such as Auth0. A JWT is valid when:

- it is signed with a public key of the IdP;
- its `iss` is `identity_provider.issuer`;
- its `aud` names one of `validation.audiences`, or of `protected_agent.authentication.audiences` when `validation.audiences` is empty (not checked in every case, see below);
- it has an `exp`, and it is not expired (`exp`), not too early (`nbf`) and not issued in the future (`iat`), with one second allowed for a clock difference.

The IdP is not asked about a JWT, so a token that it revoked stays valid until it expires.

- **When `aud` is checked.** Only at the start of a workflow. With `token_service`, offline validation never checks `aud`: the gateway checks the audience of the user's token against `protected_agent.authentication.audiences`, and a later hop is a request with an `X-IK-Token`. Without `token_service`, a later hop arrives with the delegated token of the previous hop as its bearer token, and a token whose `act` claim is an object is valid whatever its `aud` - as with introspection, which checks no `aud` at all without `token_service`.
- **Scopes.** Passed on as one space-separated string, read from `scope` (string or array) or, when the JWT has no `scope`, from `scp` (string or array).
- **Opaque tokens.** Offline validation reads only a JWT. An opaque token goes to `introspect_endpoint` when it is set (valid when reported active; `aud` not checked). Without `introspect_endpoint`, an opaque token from a caller is refused with `401`, and an opaque delegated token the IdP issued for the request fails the request with `500`, with an error log that names `introspect_endpoint`.
- **Keys.** `validation.keys`, else `validation.jwks_uri`, else the key set the discovery document of `issuer` names. A fetched set is kept for `validation.cache_ttl`. A token signed with a key ID the kept set does not have makes the gateway fetch the set again, at most once in 5 minutes; in the 5 minutes after such a fetch, a token signed with a newer key is refused.
- **Answers.** A refused token is answered and audited like an inactive token of introspection: `401`, and an audit record that the subject token cannot be introspected. Keys that cannot be read, or a token that cannot be validated for another reason: `502`. Every refused token is logged at info level with the reason; a mismatch shows the token's `iss` and `aud` beside the `issuer` and audiences they were compared with, so a wrong `issuer`, such as one without the trailing slash that Auth0 writes, shows in the log.

Auth0 with the IndyKite Token Service, only the keys that matter here (`<AGENT_API_IDENTIFIER>` is the API identifier of the protected agent in Auth0); `token_service.client_auth` is set as in the [Token Service](#token-service-token_service-optional) section:

```yaml
identity_provider:
  base_url: https://<AUTH0_TENANT_DOMAIN>
  client_credential_endpoint: /oauth/token
  # Auth0 has no token exchange; the Token Service exchanges the tokens. The key is still required.
  exchange_endpoint: /oauth/token
  # Auth0 refuses a client credentials grant without an audience.
  client_credential_audience: <TOKEN_SERVICE_API_IDENTIFIER>
  # With the trailing slash, as Auth0 writes it into the iss of its tokens.
  issuer: https://<AUTH0_TENANT_DOMAIN>/
  validation:
    type: offline
protected_agent:
  authentication:
    audiences: [<AGENT_API_IDENTIFIER>]
token_service:
  base_url: <TOKEN_SERVICE_BASE_URL>
  exchange_endpoint: /oauth2/token
  introspect_endpoint: /oauth2/introspect
```

The Token Service validates the tokens of Auth0 offline too: its `token_introspection` needs a `jwt` matcher with offline validation for the issuer of Auth0 and each audience, one for the subject token (`<AGENT_API_IDENTIFIER>`) and one for the actor token (`client_credential_audience`); see [token-service.md](token-service.md).

## Token Service (`token_service`, optional)

Whether the section is filled in decides how the gateway obtains and forwards the delegation token:

- **Left out** - the IdP exchanges the tokens at `identity_provider.exchange_endpoint` and its delegation token **replaces** the caller's token in `Authorization`; the downstream's own policies reach the chain as `$token`. An incoming `X-IK-Token` is ignored and removed from the forwarded request.
- **Filled in** - the issuer named here mints the delegation token: the IndyKite Token Service, or an IdP that supports the RFC 8693 exchange with the user's token as `subject_token` and the agent's client-credentials token as `actor_token`, takes its own delegated token as `subject_token` on a later hop and nests the previous `act`, keeps the subject's `sub` and writes the actor as `act.sub`, and answers RFC 7662 introspection of its tokens with their `act` claim. The caller's token travels in `Authorization` as `authorization_header.forward` decides (by default when issued for this agent) and the delegation token beside it in **`X-IK-Token`** (`$ik_token` downstream). A workflow then starts only at the agent the user's token was issued for, a later hop needs only its `X-IK-Token`, and `protected_agent.authentication.audiences` becomes required.

In both cases the gateway sends the delegation token in `X-IK-Token` on its own admission call, so the admission policy reads `$ik_token.act_chain` either way. Two policy features depend on what the issuer writes into `act`, both of which the IndyKite Token Service writes: `act.type` on every level (without it the platform looks each actor up by `external_id` alone, and `$ik_token.act_chain_types` is null), and `act.intent`.

| Field                       | Required | Notes |
|-----------------------------|----------|-------|
| `base_url`                  | yes      | Issuer location, e.g. `https://token-service.example.com`. |
| `exchange_endpoint`         | yes      | `/oauth2/token` for the IndyKite Token Service. |
| `introspect_endpoint`       | yes      | `/oauth2/introspect` for the IndyKite Token Service. |
| `audience`                  | no       | The audience asked for in every exchange, so the audience of every delegation token; `protected_agent.authentication.audiences` when left out. The delegation token travels on to the next gateway, so every gateway of a deployment should ask for the same one, listed in the Token Service's `idp.audiences` (else `invalid_target`); the Token Introspect configuration for the delegation tokens names it. |
| `client_auth.type`          | yes      | Only `client_secret_basic`. |
| `client_auth.client_id`     | yes      | What the issuer knows the gateway as - for the IndyKite Token Service its own `idp.client_auth.client_id`, **not** the IdP credentials under `protected_agent`. |
| `client_auth.client_secret` | yes      | The matching secret. |

Env-var form: `JARVIS_TOKEN_SERVICE_BASE_URL`, `JARVIS_TOKEN_SERVICE_EXCHANGE_ENDPOINT`, `JARVIS_TOKEN_SERVICE_INTROSPECT_ENDPOINT`, `JARVIS_TOKEN_SERVICE_AUDIENCE`, `JARVIS_TOKEN_SERVICE_CLIENT_AUTH_TYPE`, `JARVIS_TOKEN_SERVICE_CLIENT_AUTH_CLIENT_ID`, `JARVIS_TOKEN_SERVICE_CLIENT_AUTH_CLIENT_SECRET`. The `identity_provider` section stays required: it introspects the caller's token and issues the actor token.

## Protected agent (`protected_agent`, required)

| Key                          | Meaning |
|------------------------------|---------|
| `base_url`                   | `a2a`: where the agent card is read; requests go to the JSON-RPC URL the card declares, on the scheme and host of this URL. `mcp`: the **full URL of the MCP endpoint of the server**, with its path, unencoded, without a fragment, and with its query when the server needs one, e.g. `http://mcp-server:8080/mcp/v1/gid:AAAA…`. Every accepted request goes to this URL with the request's query appended; the request path is not used to build it, and may differ from the path of `service.base_url`. |
| `protocol`                   | `a2a` (default) or `mcp`; anything else fails startup with *invalid protected_agent protocol*. |
| `node_type`                  | Optional, no default: the IKG node type of the protected agent, the resource type of the admission evaluation, used only when the delegation token carries no `act.type`. Without either, the type is `Agent`. When the token has `act.type` (the Token Service writes its `idp.actor_type`, `Agent` by default) that type is used; when it differs from this setting, every request is refused with an `ERROR` record naming both. |
| `authentication.type`        | Only `credentials`. |
| `authentication.client_id`, `client_secret` | The protected agent's client at the IdP, used for the client credentials grant. The `sub` of that token is the agent's name in the chain. |
| `authentication.audiences`   | Without `token_service`: optional list sent as `audience` on the exchange. With `token_service`: **required** - the audiences of user tokens this gateway accepts in `Authorization` as the start of a workflow (any other token is `401 Access token not issued for this agent`), and the audiences asked for in the exchange unless `token_service.audience` is set. Each exchange audience must be in the Token Service's `idp.audiences`. |

## A2A card cache (`a2a`, optional)

`cache_ttl` (default `5m`) is how long the protected agent's card, and the client built from it, are kept; `cache_update_after` (defaults to `cache_ttl`, must not exceed it) the age after which the card is fetched again; `cache_update_after_error` (default `10s`, must not exceed `cache_update_after`) how long a failed card fetch is returned to every call before the next attempt. A new delegation token causes no new card fetch.

## Authorization header (`authorization_header`, optional, with `token_service`)

`forward` (default `correct_audience`): what the protected agent gets in `Authorization`; the delegation token goes in `X-IK-Token` with every value.

- `none` - nothing; the agent cannot use the user's token to start a new workflow as the user.
- `correct_audience` - a bearer token only when it is issued for this agent: the IdP reports it active and its `aud` names one of `protected_agent.authentication.audiences`. A credential that is not a bearer token passes unchanged; any other bearer token is dropped and the request goes on. When the IdP fails or answers `429`, the request fails, since the gateway cannot tell whom the token is for. At the entry the user's token is always issued for this agent, so it is passed on.
- `all` - `Authorization` exactly as the caller sent it.

Any other value stops the gateway: `invalid authorization_header.forward "…", must be one of none, correct_audience, all`. The other headers of the caller are passed on in both modes, except the hop-by-hop ones (`Connection` and the headers it names, `Keep-Alive`, `Proxy-Authorization` and the like). Without `token_service`, an A2A agent gets no header of the caller, and an MCP server gets all of them but `Authorization`, `X-IK-Token` and `Accept-Encoding`.

`same_user_check` (default `true`): on a later hop, refuse a bearer token in `Authorization` whose `sub` differs from the delegation token's (`401 Invalid delegated token, subject mismatch`). Switch it off for a flow whose `Authorization` carries something other than the user's token, such as the calling agent's service token: the gateway then does not read the bearer token of a later hop at all, and whoami and the admission call receive the delegation token in its place, so the subject stays the user named in the delegation token.

## IBAC and Intent Agent (`ibac`, `intent_agent`, optional)

With `ibac.enabled` on, a gateway in front of an A2A agent asks the [Intent Agent](https://developer.indykite.com/guides/guide-intent-agent#gateway) about every A2A message with text before forwarding it, after its own admission check, a gateway in front of an MCP server checks the mappings of invocations whose delegation token carries an intent, and an A2A gateway filters the extended card to the skills that fit the caller's intent (below). Off (default), neither happens, and the `intent_agent` and `ibac.capabilities` settings are not read. The [IBAC engine guide](https://developer.indykite.com/guides/guide-ibac) covers the model behind the switch.

**The intent in the delegation token (a2a, with `token_service`).** A message the Intent Agent found an intent in gets a second exchange of the delegation token: the same subject token and actor as the first, plus the intent's evaluations that fit the skills of the agent (below) in the `intent` parameter, exactly as the Intent Agent wrote them, with no field it left out or left empty, which the issuer writes into `act.intent` of this hop. The gateway authorizes on the token of the first exchange; the agent receives the token of the second in `X-IK-Token`, so the next hop and the platform see what this hop is about to do. This needs an issuer that knows the `intent` parameter, such as the IndyKite Token Service ([`token-service.md`](token-service.md)): a token that comes back without all the evaluations sent in the second exchange is refused with `502` `cannot delegate the token with the intent`. The gateway reads an intent of at most 64 evaluations; without `token_service`, a larger one is a `502`. With `token_service`, two limits apply: the intent the Intent Agent extracted may have at most 64 evaluations, and the evaluations that fit the skills of the agent - the ones the second exchange sends - at most what the Token Service accepts (`idp.max_intent_evaluations`, `10` by default). An intent over either limit is neither forwarded nor cut down: the gateway answers in place of the agent, as for a failed task, with the error `The request asks for too much at once: its intent has <n> evaluations, too many for one request.`, the reason `intent_too_large` and the obligation `Send the request in smaller parts.` Keep `idp.max_intent_evaluations` at least as large as the number of evaluations the agent's skills cover in your users' intents. A delegation token the Token Service finds too large, from either exchange, is refused with `403` `Authorization check failed`; a `429` of the second exchange goes to the caller, as on the first.

**The skills of the agent (a2a, with `token_service`).** Before the second exchange, the gateway compares the intent of every A2A message with the skills of the agent the caller may use - the permitted skills with capability checks on, every skill of the agent with them off. A skill covers an evaluation when the evaluation's subject type, resource type and action match one of its `x-coaz-mappings` (in the skill entry of the agent card). Only the evaluations a skill covers go into the second exchange, so the agent's `X-IK-Token` carries only that part of the intent; an intent that fits no skill refuses the message with `403`, and the agent does not get it. The Token Service's evaluation limit counts only the evaluations that fit. A skill with a mapping that cannot be read covers nothing. A skill without a mapping covers every evaluation with `ibac.capabilities.unmapped: allow` and nothing with `deny` - and since a message does not name the skill it uses, one permitted skill without a mapping lets the whole intent through under `allow`: give every skill a mapping, or set `deny`. When the agent card, or its skills with their mappings, cannot be read, the message is refused with `502` and `["cannot read the skills of the agent"]`. A message without text has no intent of its own and is not sent to the Intent Agent: it is compared with the newest intent of its chain, if it carries one. Each comparison writes an `IBAC_DISCOVERY` record with every evaluation and the skills it matched; the `INTENT` record says how many evaluations fit.

**The mapping check (mcp, an intent in the delegation token).** When the delegation token of the request carries an intent, written by an earlier hop, the gateway also checks each invocation (`tools/call`, `resources/read`, `resources/subscribe`, `prompts/get`, `subscriptions/listen`) against the `x-coaz-mappings` of the capability it names. It keeps a catalog of the server's tools, resources and prompts with their mappings, filled from every list that passes through it (before filtering) and kept for `ibac.capabilities.cache_ttl`; a list adds and refreshes entries and removes none, since a list can be one page of several. For a capability it has not seen listed, it first lists the server itself - every page of that kind, with the tokens of the request - and that list fills the catalog and never reaches the caller; a server that cannot be listed fails the call with `502` `cannot list the capabilities of the MCP server`. Then:

- a mapping that cannot be read - `403`, JSON-RPC `-31403` `Forbidden: the named tool has an invalid mapping` (or `resource`, `prompt`);
- no mapping, or a capability the server does not list - goes on with `ibac.capabilities.unmapped: allow` (default), so the permitted set alone decides; `403` / `-31403` `Forbidden: the named tool has no mapping` with `deny`;
- a valid mapping - is checked twice:
  - **against the intent:** the call goes on only when at least one evaluation of the current intent (the newest in the token's `act` chain) matches a mapping by subject type, resource type and action; a mapping that lists no action accepts any action. The ids of a mapping are read from the call - `$request` is the `params` of the request, `$token` the claims of the delegation token - never from the intent; an expression with no value, or one that is not a non-empty string, does not match, so a call without the argument a mapping reads is refused. No match - `403` / `-31403` `Forbidden: the named tool does not match the intent`;
  - **at the platform:** for every matched mapping whose subject and resource both name an id, one evaluation is resolved (the resource with its id, the action of the matched evaluation of the intent), and the gateway sends the evaluations of the request in one `POST /access/v1/evaluations`, with the subject from whoami and the same headers and context as the admission call. The call goes on only when the platform allows every one; otherwise `403` / `-31403` `Forbidden: the caller may not access the data the named tool uses`. When the platform cannot be asked, the call fails with the platform's status and the server does not get it. The answers are kept like an admission decision, for `authzen.cache_ttl`. The policies that decide these evaluations are your own KBAC policies (e.g. a `Person` may `READ` a `Document`).

The platform is not asked when no evaluation is resolved - right for a mapping that names no resource id, such as a search, but it also happens for a mapping that lists no action matched by an evaluation of the intent without an action. Such a call goes on unchecked, so **a mapping that names ids should list its actions and name the id of its subject**. A request that names several capabilities goes on only when every one passes. Without an intent in the delegation token it does not run: the gateway lists nothing itself and refuses nothing. Each check writes `IBAC_USAGE` audit records, and a call with resolved evaluations a `RESOLVED_EVALUATIONS` record (below).

**The list filter (mcp, an intent in the delegation token).** The `tools/list`, `resources/list` and `prompts/list` answers are also filtered by the current intent: after the permitted set (capability checks on; with them off nothing is removed first), an entry stays when one of its mappings matches the subject type, resource type and action of at least one evaluation of the intent - an intent can have several steps, so an entry that serves one of them stays. An entry with a mapping that cannot be read is removed; an entry without one stays with `ibac.capabilities.unmapped: allow` and is removed with `deny`. Nothing is refused: a list can come back empty. Without an intent, the lists are filtered to the permitted set only, or not at all with capability checks off. The list's `DISCOVERY` record says whether the intent filtered it (`discovery.kept` counts what is left), and `IBAC_DISCOVERY` records name the entries that matched each evaluation.

**The intent filter of the extended card (a2a, an intent in the delegation token).** In front of an A2A agent, the extended card then lists only the skills that fit the caller's current intent - of the permitted skills with capability checks on, of every skill of the agent with capability checks off: the newest intent in the `act` chain of the delegation token. A skill fits when the subject type, the resource type and the action of at least one evaluation of the intent match one of its mappings, `x-coaz-mappings` in the skill entry of the agent card. The gateway keeps the skills of each extended card the agent answers with, with their mappings, for `ibac.capabilities.cache_ttl`. A skill without a mapping follows `ibac.capabilities.unmapped`: with `allow` it stays on the card, with `deny` it is dropped. A skill whose mapping cannot be read, or whose id the card lists twice, is dropped. Each of these groups gets one `IBAC_DISCOVERY` audit record with its skill ids and the reason code (`missing_coaz_mapping` or `invalid_coaz_mapping`); the skills with a mapping are matched, with one `IBAC_DISCOVERY` record per at most 64 skills. The card's `DISCOVERY` record counts the skills kept after both filters. Without an intent in the token, the card is filtered to the permitted set only (with capability checks on), and its `DISCOVERY` record says that IBAC did not run because the delegated token carries no intent. With capability checks off, the `DISCOVERY` record carries no permitted set. When the skills of the card cannot be read with their mappings, the gateway answers with an error and no card.

| Key                     | Default        | Meaning |
|-------------------------|----------------|---------|
| `ibac.enabled`          | `false`        | Switches the Intent Agent call on. On, in front of an A2A agent, `intent_agent.base_url` is required. |
| `intent_agent.base_url` | -              | Where the Intent Agent serves its agent card; an absolute `http` or `https` URL. |
| `intent_agent.audience` | `intent_agent` | Audience of the client credentials token the gateway gets for the Intent Agent; must match the Intent Agent's `EXPECTED_TOKEN_AUDIENCE`. |
| `intent_agent.timeout`  | `45s`          | How long one prompt may take, the token grant included; longer answers `504`. Must be positive. |
| `ibac.capabilities.cache_ttl` | `5m`     | How long the gateway keeps a capability with its mappings after it was last listed: a tool, resource or prompt of an MCP server (mcp mode), a skill of the card the agent publishes or of the extended card (a2a mode; for a skill on both cards, the entry of the published card counts). Must be positive. |
| `ibac.capabilities.unmapped`  | `allow`  | With an intent in the delegation token: mcp mode, the call of a capability without a mapping goes on (`allow`, the permitted set alone decides) or is refused with `403` (`deny`); a2a mode, a skill without a mapping stays on the extended card (`allow`) or is dropped (`deny`). A mapping that cannot be read refuses the call, or drops the skill, in both settings. |
| `audit.include_prompt`  | `false`        | Adds the prompt, the reason of a failed task, and the text the model answered with in place of an intent, to the `INTENT` audit records. Off, those records carry none of them, since all three can quote the user. |

## AuthZEN (`authzen`, required)

| Key                        | Default | Meaning |
|----------------------------|---------|---------|
| `base_url`                 | -       | AuthZEN API of the region, e.g. `https://eu.api.indykite.com/access/v1`. |
| `action`                   | -       | The action of the admission evaluation, the one the admission policy lists, e.g. `CAN_TRIGGER`. |
| `input_params`             | -       | Optional map sent as `context.input_params` in every admission call; a policy reads a value as `$name`, and the platform refuses a request that lacks a value the policy reads. A key has 2 to 20 lowercase letters, digits or `_` and starts with a letter; a text value has 1 to 256 bytes; the keys the platform fills are refused (`token`, `ik_token`, `subject_external_id`, `subject_id`, `subject_type`, `resource_external_id`, `resource_type`). |
| `policy_tags`              | -       | Optional list sent as `context.policy_tags`, so that only policies carrying at least one of the tags apply. A tag has 1 to 20 letters or digits, listed once. When a project uses tags, every gateway of the project should send them: a call without tags also reaches the tagged policies and their required parameters. |
| `subject_types`            | -       | Not read: the subject type comes from whoami. A value left over from an older configuration is ignored. |
| `cache_ttl`                | `5m`    | How long an admission decision and a permitted set are kept, per subject, resource type (label), chain and token claims. |
| `cache_update_after`       | `cache_ttl` | Age after which the next request triggers a background re-evaluation. Must not exceed `cache_ttl`. |
| `cache_update_after_error` | smaller of `10s` and `cache_update_after` | How long a failed evaluation is served before a retry. Must not exceed `cache_update_after`. |
| `capabilities.enabled`     | `true`  | Capability checks (see [`architecture.md`](architecture.md#capability-checks)). `false`: no capability question is asked and every request gets the admission decision. Env `JARVIS_AUTHZEN_CAPABILITIES_ENABLED`. |
| `capabilities.action`      | `CAN_USE` | The action of every capability search, the one the capability policies list. An empty value stops the gateway. |
| `capabilities.labels.tools`, `.resources`, `.prompts`, `.skills` | `Tool`, `McpResource`, `Prompt`, `Skill` | The IKG node types of the capabilities of each kind (`skills` = the skills of an A2A extended card). Two kinds may share a label; an empty value stops the gateway. Env `JARVIS_AUTHZEN_CAPABILITIES_LABELS_TOOLS` and so on. |

Example: to restrict a gateway to `wf1`, set `input_params` to `workflow_ids: ["wf1"]` and `policy_tags` to `["pinned"]`, and add `AND wf.external_id IN $workflow_ids` to a copy of the admission policy that carries the tag `pinned`.

## CORS (`cors`, optional)

`allowed_origins` (env `JARVIS_CORS_ALLOWED_ORIGINS`, space-separated): the origins a browser may call the paths that need a token from - the MCP endpoint in `mcp` mode, the JSON-RPC paths and the extended agent card in `a2a` mode. Each entry is `scheme://host[:port]`, without path, query, fragment or credentials, e.g. `https://mcp-client.example.com`; the single entry `*` allows every origin. **Empty by default: no origin is allowed** until one is listed. The comparison is exact, on the scheme and host lower-cased and without the default port.

| Gateway | Path | Allowed origins | Methods |
|---------|------|-----------------|---------|
| `mcp` | the two OAuth metadata paths | every origin (`*`) | `GET, HEAD` |
| `mcp` | the path of `service.base_url` | `allowed_origins` | `GET, POST, DELETE` |
| `mcp` | any other path | none - the path is `404` | - |
| `a2a` | `/.well-known/agent-card.json`, a `GET` without `Authorization` (public card) | every origin (`*`) | `GET` |
| `a2a` | `/.well-known/agent-card.json` otherwise (a `GET` with `Authorization`: the extended card, or the public card for a caller the gateway refuses; JSON-RPC), and any other path | `allowed_origins` | `GET, POST` |

- `OPTIONS` on these paths is answered by the gateway with `204` and `Allow: <methods>` before the token is read; nothing is forwarded. A preflight from an allowed origin also gets `Access-Control-Allow-Origin` (`*` on a public path or with `*` listed, else the request's origin), `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers: Authorization, X-IK-Token, Content-Type, Accept, MCP-Protocol-Version, Mcp-Session-Id, Last-Event-ID, Mcp-Method, Mcp-Name, A2A-Version, A2A-Extensions` (on the MCP endpoint also the `Mcp-Param-{Name}` headers the preflight asks for) and `Access-Control-Max-Age: 7200`. On the agent card path only a `GET` preflight that does not name `Authorization` counts as public.
- Other requests from an allowed origin get `Access-Control-Allow-Origin` and `Access-Control-Expose-Headers: WWW-Authenticate, Mcp-Session-Id` on every answer, the gateway's `400` / `401` / `403` and forwarded answers and streams included. Answers on non-public paths carry `Vary: Origin`; answers on public paths always carry `Access-Control-Allow-Origin: *`.
- A request from an origin that is not allowed, or without `Origin`, gets no CORS headers and is otherwise processed normally - not refused with `403`; the browser refuses the answer.
- The gateway never sends `Access-Control-Allow-Credentials` (tokens travel in `Authorization`, not cookies), drops the MCP server's own `Access-Control-*` headers, and forwards `Origin` unchanged - an MCP server that checks `Origin` must accept the listed origins too.

## ContX IQ (`contx_iq`, required)

| Key                                       | Meaning |
|-------------------------------------------|---------|
| `base_url`                                | ContX IQ API of the region, e.g. `https://eu.api.indykite.com/contx-iq/v1`. |
| `app_agent_credentials_token`             | The AppAgent credential, sent as `X-IK-ClientKey` to ContX IQ whoami and to AuthZEN (`Authorization` + `ContXIQ` API permissions). |
| `cache_ttl`                               | Default `5m`: how long a whoami answer is kept, `0` keeps none; a change of a Token Introspect configuration (e.g. its `ikg_node_type`) reaches the gateway after up to `cache_ttl`. |
| `cache_update_after`, `cache_update_after_error` | Still checked at startup with the same ordering rules as under `authzen`, but without effect. |
| `query_id`, `allowed_workflow_id`         | **No longer used**: the gateway runs no Knowledge Query. `query_id` is ignored; a non-empty `allowed_workflow_id` stops the gateway at startup. Restrict a gateway through the admission policy with `authzen.input_params` and `authzen.policy_tags` instead. |

## Audit (`audit`, optional, file only)

Without an `audit` section nothing is recorded. With one, records are delivered inline, or through a background queue when an `audit.async` section is present (a full queue drops records with the log line `dropping payload, async queue is full`). A webhook that does not answer within 10 seconds loses the record, like one that cannot be reached, and nothing else; without `audit.async` the gateway waits for the sink before it answers, at most 10 seconds for each record. On shutdown the queued records are delivered for at most 5 seconds; the rest is dropped, and the warning `audit: dropping payloads, the queue was not drained in time` logs how many. The compact spellings of the five webhook-auth and queue keys - `apikey`, `apikeyheader`, `mtlscertificatepath`, `mtlsprivatekeypath`, `buffersize` - are deprecated: the gateway reads one of them only when its documented key is not set, and logs a warning for each. An older image reads only the compact spellings.

| Key | Meaning |
|-----|---------|
| `delivery` | `file` or `webhook`; the matching sub-section is required. |
| `file.storage_path` | Directory for the files, named `audit-<service.name>-…`. Must be writable by user `65532`. |
| `file.format` | `json`, `csv` or `txt`. |
| `file.rotation_strategy` | `time`, `size` or `size-and-time`. Required. |
| `file.rotation_interval`, `file.rotation_max_bytes` | Defaults `24h` and `104857600` (100 MiB). |
| `http.url`, `http.method` | Webhook destination; method `post` or `put`. Records are sent as JSON. |
| `http.auth.type` | `no-auth`, `api-key` or `mTLS`. |
| `http.auth.api_key`, `api_key_header` | For `api-key`; the header defaults to `X-API-Key`. |
| `http.auth.mtls_certificate_file_path`, `mtls_private_key_path` | For `mTLS`; both required. |
| `async.buffer_size` | Queue length, default `512`. |
| `include_prompt` | Default `false`: whether the `INTENT` records carry the prompt, the reason of a failed task, and the text the model answered with in place of an intent. |

The demo uses a webhook pointed at the chatbot, which is why audit decisions show up in the chatbot UI in real time:

```yaml
audit:
  delivery: webhook
  http:
    url: http://chatbot:3000/api/push-update
    method: post
    auth:
      type: no-auth
```

## Telemetry

Every step a request waits for is a span in the trace of the request, named `agent-gateway <step>`, and a duration in the histogram `indykite_agent_gateway_step_duration_seconds`. The span and the metric carry the same labels:

| Label     | Values |
|-----------|--------|
| `step`    | The step, see the next table. |
| `outcome` | `ok`: the step succeeded. `refused`: the step answered no - a denied decision, a token the IdP or the Token Service reports inactive, a token that offline validation refuses, an intent that does not match, a failed task of the Intent Agent. `canceled`: the step failed because its request ended first, such as when the caller went away. `error`: the step failed; an introspection answered with a status, such as `401` for the credentials of the gateway, is an `error`, and so are keys that offline validation cannot read and an opaque delegated token in offline validation without `introspect_endpoint`. Only the span of an `error` step has the error status, so an alert on `error` does not fire on what callers do. |
| `cache`   | `hit`: answered from the cache of the gateway. `miss`: the request made the call. `shared`: the request waited for the same call of another request. `none`: a step without a cache, a value that cannot be kept, or a request that stopped waiting. |

| `step`               | What it measures | More labels | `cache` |
|----------------------|------------------|-------------|---------|
| `introspection`      | An introspection of a token, or its offline validation, the fetch of the keys included. | `peer` | `none` |
| `token_exchange`     | A token exchange, the first one or the one with the intent. | `peer`, `exchange` (`first`, `intent`) | `none` |
| `actor_token`        | The client credentials token of the gateway. | - | `hit`, `miss`, `shared`, `none` |
| `whoami`             | ContX IQ `whoami`. | - | `hit`, `miss`, `shared`, `none` |
| `kbac_admission`     | The AuthZEN admission evaluation. | - | `hit`, `miss`, `shared` |
| `kbac_permitted_set` | One AuthZEN resource search of the permitted set. | `resource_type` | `hit`, `miss`, `shared` |
| `intent_agent`       | The call of the Intent Agent. | - | `none` |
| `ibac_discovery`     | Filtering a list or a card by the intent. | - | `none` |
| `ibac_usage`         | Checking a call against the intent. | - | `none` |
| `platform_checks`    | The AuthZEN `evaluations` request with the resolved evaluations. | - | `hit`, `miss`, `shared` |
| `catalog_fill`       | Listing the MCP server, or reading the agent cards, to learn the capabilities and their mappings. | `kind` | `none` |
| `agent_card`         | Reading the card an A2A agent publishes, for every call to the agent. | `agent` (`protected_agent`, `intent_agent`) | `hit`, `miss`, `shared`, `none` |

- `peer` is `identity_provider` or `token_service`.
- The count of the histogram by `cache` gives the hits and the misses of each cache. A `whoami` for a token without a subject is not kept, and is `none`.
- A caller that gives up because a service is slow is `canceled` too, so watch the duration of a step as well as its errors.
- The Intent Agent answers both a prompt without an intent and a failure of its own with a failed task, so an `intent_agent` step that is `refused` can also be an outage of the Intent Agent; only a call that fails, a bad answer or a timeout is an `error`.
- `catalog_fill` runs for a capability the gateway has not seen listed. In front of an A2A agent with `ibac.enabled`, a Token Service and capability checks off, it also runs for every message, so its count then follows the messages.
- A step can run within another step, so the durations of the steps of a request do not add up to the duration of the request: `agent_card` runs within `intent_agent` and, when the skills of the protected agent are read, within `catalog_fill`.
- A call to AuthZEN and ContX IQ carries the trace on, so the IndyKite service continues the same trace. A call to the IdP or the Token Service sends no trace header.

## Startup errors

A configuration problem stops the process with one of these messages in the log.

| Message | Cause |
|---------|-------|
| `invalid identity_provider configuration: missing <key>`, `… client_credential_renew_before must not be negative` | One of the four IdP keys is absent, or the renewal margin is negative. |
| `missing authentication.audiences in protected_agent configuration`, `invalid authorization_header.same_user_check: …`, `invalid authorization_header.forward "…", must be one of none, correct_audience, all` | With `token_service`, the entry audiences are absent, `same_user_check` is not a boolean, or `forward` has another value. |
| `intent_agent.base_url is required when ibac.enabled is on in front of an A2A agent`, `intent_agent.base_url must be an absolute http or https URL`, `intent_agent.timeout must be positive`, `ibac.capabilities.cache_ttl must be positive, got …`, `ibac.capabilities.unmapped must be allow or deny, got "…"` | Incomplete `intent_agent` section with `ibac.enabled` on, or an invalid `ibac.capabilities` value. |
| `invalid token_service configuration: missing <key>`, `client_auth of type "client_secret_basic" requires client_id and client_secret`, `client_auth has invalid type "…" (want "client_secret_basic")` | Incomplete Token Service section. |
| `cannot get protected_agent base_url`, `invalid protected_agent protocol`, `missing client_id in protected_agent configuration`, `missing client_secret in protected_agent configuration` | Incomplete protected agent section. |
| `cannot get service base_url, the public URL of the gateway`, `service base_url must be an absolute URL`, `cannot get identity_provider openid_configuration_url` | In `a2a` mode, the settings the served agent card needs are absent. |
| `protected_agent base_url must be the full URL of the MCP endpoint of the server, with its path, unencoded, and without a fragment`, `cannot get service base_url, the public URL of the MCP endpoint at the gateway`, `service base_url must be the full public URL of the MCP endpoint at the gateway, …`, `cannot get identity_provider issuer`, `identity_provider issuer must be an absolute URL without a query or fragment` | In `mcp` mode, one of the three endpoint settings is absent or malformed, e.g. a `protected_agent.base_url` without a path or a percent-encoded `gid%3A`. |
| `missing required authzen.base_url`, `missing required authzen.action` | Incomplete AuthZEN section. |
| An empty `authzen.capabilities.action` or an empty `authzen.capabilities.labels.*` value | Stops the gateway as well; remove the key to get the default, or give it a value. |
| `cors.allowed_origins: invalid origin "…", it must be scheme://host[:port] without a path, query, fragment or credentials`, `cors.allowed_origins: "*" must be the only entry` | An entry that is not an origin (including `null`, or a trailing `/`), or `*` next to another entry. |
| `missing required contx_iq.base_url`, `missing required contx_iq.app_agent_credentials_token in configuration` | Incomplete ContX IQ section. |
| `contx_iq.allowed_workflow_id is no longer supported: restrict the workflows in the admission policy and pass the values with authzen.input_params and authzen.policy_tags` | A configuration from before the admission policy still restricts the gateway to one workflow. |
| `authzen.input_params must be a map: …`, `authzen.input_params: the key "…" is reserved, the platform fills it`, `… must have 2 to 20 lowercase letters, digits or underscores and start with a lowercase letter`, `… the value of "…" must have 1 to 256 bytes`, `authzen.policy_tags: the tag "…" must have 1 to 20 letters or digits`, `… the tag "…" is listed twice` | An `input_params` or `policy_tags` value the platform would refuse, including invalid JSON in `JARVIS_AUTHZEN_INPUT_PARAMS`. |
| `<section>.cache_ttl must not be negative, got …`, `<section>.cache_update_after (…) must not exceed <section>.cache_ttl (…)`, `<section>.cache_update_after_error (…) must not exceed <section>.cache_update_after (…)` | Cache durations out of order, for `authzen`, `contx_iq` or `a2a`. |
| `invalid port value … - not in range` | `service.port` or `service.healthcheck_port` is not a valid TCP port. |
| `audit: unknown delivery type "…", must be one of: file, webhook`, `audit: http url is required`, `audit: http method must be POST or PUT, got "…"`, `audit: unsupported auth type "…"`, `audit: api-key auth requires api_key`, `audit: mTLS requires mtls_certificate_file_path and mtls_private_key_path`, `audit: file storage path is required`, `audit: file rotation is required and must be one of "time", "size", "size-and-time"` | Incomplete audit section. On an older image the two auth messages name the keys in snake_case, but the values are read only from `apikey`, `mtlscertificatepath` and `mtlsprivatekeypath`. |

## Per-instance values

Each IAG instance must override these (and only these need to differ in a multi-instance deployment):

- `service.name` / `JARVIS_SERVICE_NAME`, `service.port` / `JARVIS_SERVICE_PORT`, `service.base_url` / `JARVIS_SERVICE_BASE_URL`
- `service.healthcheck_port` / `JARVIS_SERVICE_HEALTHCHECK_PORT` (only when instances share a network namespace)
- `protected_agent.base_url` / `JARVIS_PROTECTED_AGENT_BASE_URL`, `protected_agent.protocol` / `JARVIS_PROTECTED_AGENT_PROTOCOL`
- `protected_agent.authentication.client_id` / `JARVIS_PROTECTED_AGENT_AUTHENTICATION_CLIENT_ID`, `…_CLIENT_SECRET`
- `protected_agent.authentication.audiences` / `JARVIS_PROTECTED_AGENT_AUTHENTICATION_AUDIENCES` (with the Token Service: which user tokens may start a workflow here)
- `authzen.input_params` / `JARVIS_AUTHZEN_INPUT_PARAMS` and `authzen.policy_tags` / `JARVIS_AUTHZEN_POLICY_TAGS`, when a gateway is pinned to some workflows

Example mapping from iag-mcp-demo:

| IAG instance         | Port    | Protected agent URL          | Client-id env var              |
|----------------------|---------|------------------------------|--------------------------------|
| `orchestrator-iag`   | `8881`  | `http://orchestrator:6001`   | `ORCHESTRATOR_IDP_CLIENT_ID`   |
| `retriever-iag`      | `8882`  | `http://retriever:6002`      | `RETRIEVER_IDP_CLIENT_ID`      |
| `weather-iag`        | `8884`  | `http://weather:6004`        | `WEATHER_IDP_CLIENT_ID`        |

## Env-var form (Docker Compose pattern)

One base service with the shared variables, extended once per gateway with the per-instance values above; a small mounted file carries the `audit` section, since audit cannot be enabled from variables.

```yaml
services:
  iag-base:
    image: indykite/agent-gateway:<tag> # pin a release; latest lags weeks behind
    command: ["--config=/app/config.yaml"] # the file holds the audit section
    environment:
      JARVIS_SERVICE_LOG_LEVEL: info
      JARVIS_SERVICE_ENVIRONMENT: demo
      JARVIS_IDENTITY_PROVIDER_BASE_URL: ${IDP_BASE_URL}
      JARVIS_IDENTITY_PROVIDER_INTROSPECT_ENDPOINT: "oauth-introspect"
      JARVIS_IDENTITY_PROVIDER_CLIENT_CREDENTIAL_ENDPOINT: "oauth-token"
      JARVIS_IDENTITY_PROVIDER_EXCHANGE_ENDPOINT: "oauth-token"
      JARVIS_IDENTITY_PROVIDER_OPENID_CONFIGURATION_URL: ${IDP_OPENID_CONFIGURATION_URL} # a2a
      JARVIS_CONTX_IQ_BASE_URL: ${INDYKITE_BASE_URL}/contx-iq/v1
      JARVIS_CONTX_IQ_APP_AGENT_CREDENTIALS_TOKEN: ${APP_AGENT_CREDENTIALS_TOKEN}
      JARVIS_AUTHZEN_BASE_URL: ${INDYKITE_BASE_URL}/access/v1
      JARVIS_AUTHZEN_ACTION: CAN_TRIGGER
      # Optional: mint the delegation token at a self-hosted Token Service instead of the IdP.
      # JARVIS_TOKEN_SERVICE_BASE_URL: ${TOKEN_SERVICE_BASE_URL}
      # JARVIS_TOKEN_SERVICE_EXCHANGE_ENDPOINT: /oauth2/token
      # JARVIS_TOKEN_SERVICE_INTROSPECT_ENDPOINT: /oauth2/introspect
      # JARVIS_TOKEN_SERVICE_AUDIENCE: agent-gateway
      # JARVIS_TOKEN_SERVICE_CLIENT_AUTH_TYPE: client_secret_basic
      # JARVIS_TOKEN_SERVICE_CLIENT_AUTH_CLIENT_ID: agent-gateway
      # JARVIS_TOKEN_SERVICE_CLIENT_AUTH_CLIENT_SECRET: ${TOKEN_SERVICE_CLIENT_SECRET}
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

Per gateway, add `JARVIS_SERVICE_NAME`, `JARVIS_SERVICE_PORT`, `JARVIS_SERVICE_BASE_URL`, `JARVIS_PROTECTED_AGENT_BASE_URL`, the agent's client id and secret, its audiences, and optionally `JARVIS_AUTHZEN_INPUT_PARAMS` / `JARVIS_AUTHZEN_POLICY_TAGS`.

## Protecting an MCP server (`protocol: mcp`)

Set `protected_agent.protocol: mcp` (or `JARVIS_PROTECTED_AGENT_PROTOCOL: mcp`) to switch the gateway from its default A2A proxy into MCP **Streamable HTTP** proxy mode. The decision sequence is identical (caller → exchange → whoami → admission → forward); only the forwarded protocol differs. A gateway in front of an MCP server needs three settings and does not start without them:

| Setting                      | Value |
|------------------------------|-------|
| `service.base_url`           | Public URL of the MCP endpoint at the gateway, e.g. `https://agents.example.com/mcp/v1/gid:AAAA…`. To keep the URL your clients already call, set it to that URL. |
| `protected_agent.base_url`   | Full URL of the MCP endpoint of the server, e.g. `http://mcp-server:8080/mcp/v1/gid:AAAA…` (for the IndyKite MCP server, `https://<region>.mcp.indykite.com/mcp/v1/<project gid>`), not the server's address alone. |
| `identity_provider.issuer`   | Issuer identifier of the IdP, e.g. `https://idp.example.com/realms/main`. |

Write both paths unencoded (`gid:`, not `gid%3A`). In MCP mode:

- The gateway serves MCP on the path of `service.base_url` only; a client that used to call other paths of the server through the gateway now gets `404`. The two OAuth metadata paths are public.
- The `Mcp-Session-Id` header and the response body pass through unchanged, streamed for SSE; the server's status is returned as is.
- IAG mints its own delegation token for the downstream MCP server (from `protected_agent.authentication.client_id` / `client_secret`) and forwards the request with it - in `Authorization` when the IdP mints it, in `X-IK-Token` next to the caller's access token when the Token Service does.
- Only the MCP protocol revisions `2025-06-18`, `2025-11-25`, and `2026-07-28` are forwarded, and the gateway reads the tool, resource or prompt each request names; there is no configuration knob for either.
- **Capability checks are on by default**: `*/list` answers are filtered and an invocation outside the caller's permitted set is `403` / `-31403`. Model the capabilities and create the `CAN_USE` policies before the gateway takes traffic, or set `authzen.capabilities.enabled: false` (`JARVIS_AUTHZEN_CAPABILITIES_ENABLED=false`).
- A browser MCP client on another origin needs that origin in `cors.allowed_origins`; its preflight is answered without a token, and it can then read the `WWW-Authenticate` of a `401` and the `Mcp-Session-Id` of an answer. Details in the *MCP protocol revisions* and *MCP request classification* sections of [`architecture.md`](architecture.md#mcp-protocol-revisions).

### iag-mcp-demo (the `mcp-iag` instance)

The `iag-mcp-demo` reference app adds one MCP-mode instance, `mcp-iag`, in front of the IndyKite MCP server; the `retriever` and `weather` agents are MCP clients routed through it instead of calling the MCP server directly. The MCP agents authenticate with their own token (`IK_APP_AGENT_KEY`), not the chatbot user token used by the A2A flows, so that token must match a Token Introspect configuration of the project (its `ikg_node_type` is the subject type an admission policy must name) and the one-agent workflow `[mcp-agent]` must exist; `JARVIS_AUTHZEN_ACTION` can be overridden on the instance.

## IBAC with a token service in front of an A2A agent (upgrade)

A gateway with `ibac.enabled` and `token_service` in front of an A2A agent compares the intent of every message with the agent's skills (above); before, it forwarded every intent. Before upgrading such a gateway:

1. With capability checks on, model the skills of the agent (`Skill` nodes, `HAS` edges with `workflow_name`, a `CAN_USE` policy). For an agent without a permitted skill, the gateway refuses every message with text with `403`, and every message without text whose chain carries an intent.
2. Give the skills on the agent card `x-coaz-mappings`. A permitted skill without a mapping covers every evaluation with `ibac.capabilities.unmapped: allow` (the default), so the whole intent passes the comparison, whatever the mappings of the other skills. With `deny` that skill covers nothing; a message is refused only when no other skill covers any of its evaluations.
3. Or switch capability checks off for that gateway (`authzen.capabilities.enabled: false`): every skill on the agent's cards then counts, and step 1 is not needed.

What changes for the agent: its `X-IK-Token` carries only the evaluations its skills cover, not the whole intent.

## Turning on capability checks (upgrade)

Capability checks are on by default in current images. Before upgrading a gateway:

1. Model the capabilities of every MCP server and the skills of every A2A agent the gateways front - nodes of the configured labels, `HAS` edges with `workflow_name` from the agent - and create one `CAN_USE` policy per label used (`SKILL.md` step 3). Without them every list of such a gateway comes back empty, every invocation is refused, and the extended card lists no skill.
2. Or switch the checks off per gateway with `authzen.capabilities.enabled: false`; it then behaves as before.
3. What callers see with the checks on: a caller admitted nowhere gets an empty `tools/list` instead of `403`, and `403` with JSON-RPC `-31403` on `tools/call`. With the checks on or off, a `prompts/get` without a prompt name is `400`. A client that read `-32003` from an A2A stream must now read `-31401` / `-31403`.

## Moving from the workflow query to the admission policy

A deployment set up when the gateway still ran a ContX IQ Knowledge Query and an AuthZEN resource search needs, in this order:

1. **Before the upgrade** (harmless to the old gateway): create the admission policy, and a Token Introspect configuration for the issuer and audience of the delegation tokens of every gateway, also without a Token Service. Delegation tokens with one shared audience need one configuration per issuer.
2. **With the upgrade**: remove any `contx_iq.allowed_workflow_id`, which stops the new gateway, and express the restriction with `authzen.input_params` and `authzen.policy_tags`. In `mcp` mode, set the three endpoint settings above. In `a2a` mode, set `service.base_url` and `identity_provider.openid_configuration_url`.
3. **After the upgrade**: remove `contx_iq.query_id` (ignored by the new gateway, required by the old one) and `authzen.subject_types` (not read), and delete the old `Workflow` trigger policy, the ContX IQ policy and the Knowledge Query it named - the new gateway no longer uses them, but the old gateway refuses every request without them.
