# Registrations

This document tracks the IANA and OpenID Foundation registrations that the AAuth Working Group drafts request: where each one has been requested, and how and when the rest will be.

Last updated: 2026-12-11.

## Requested

| Registry | Values | Spec | Request | Status |
|---|---|---|---|---|
| [HTTP Field Name](https://www.iana.org/assignments/http-fields/) | `AAuth-Requirement`, `AAuth-Access`, `AAuth-Capabilities` | [AAuth Protocol](https://openid.net/specs/aauth-protocol-1_0.html) | [http-fields#69](https://github.com/protocol-registries/http-fields/issues/69) | Provisional requested 2026-12-11 |
| [HTTP Field Name](https://www.iana.org/assignments/http-fields/) | `AAuth-Budget` | [AAuth Budgets](https://openid.net/specs/aauth-budgets-1_0.html) | [http-fields#68](https://github.com/protocol-registries/http-fields/issues/68) | Provisional requested 2026-12-11 |
| [HTTP Field Name](https://www.iana.org/assignments/http-fields/) | `Signature-Key`, `Signature-Error`, `Signature-Key-Cache`, `Accept-Signature-Scheme`, `Accept-Signature-Alg` | [OpenID Signature Keys](https://openid.net/specs/openid-signature-keys-1_0.html) | [http-fields#67](https://github.com/protocol-registries/http-fields/issues/67) | Provisional requested 2026-12-11 |
| [Well-Known URIs](https://www.iana.org/assignments/well-known-uris/) | `aauth-agent.json`, `aauth-person.json`, `aauth-access.json`, `aauth-resource.json` | [AAuth Protocol](https://openid.net/specs/aauth-protocol-1_0.html) | [well-known-uris#118](https://github.com/protocol-registries/well-known-uris/issues/118) | Provisional requested 2026-12-11 |
| [Well-Known URIs](https://www.iana.org/assignments/well-known-uris/) | `aauth-supervisor.json` | [AAuth Supervision](https://openid.net/specs/aauth-supervision-1_0.html) | [well-known-uris#117](https://github.com/protocol-registries/well-known-uris/issues/117) | Provisional requested 2026-12-11 |
| [Link Relation Types](https://www.iana.org/assignments/link-relations/) | `aauth-resource` | [AAuth Protocol](https://openid.net/specs/aauth-protocol-1_0.html) | [link-relations#76](https://github.com/protocol-registries/link-relations/issues/76) | Requested 2026-12-11 (no provisional status in this registry) |
| [URI Schemes](https://www.iana.org/assignments/uri-schemes/) | `aauth` | [AAuth Protocol](https://openid.net/specs/aauth-protocol-1_0.html#agent-identifiers) | [provisional registration](https://www.iana.org/assignments/uri-schemes/prov/aauth) | Provisional granted 2026-12-18 |

The HTTP field and well-known URI experts can move a provisional entry to permanent once the specification is final. When a spec becomes final, comment on its issue with the final reference. The `aauth` URI scheme moves to permanent by a new request to IANA after review on uri-review@ietf.org (RFC 7595 suggests four weeks).

## Not yet requested

### Media types

- **Values:**
  - AAuth Protocol: `application/aa-agent+jwt`, `application/aa-auth+jwt`, `application/aa-person+jwt`, `application/aa-resource+jwt`.
  - AAuth Events: `application/aa-subscribe+jwt`, `application/aa-event+jwt`.
- **Registry:** [Media Types](https://www.iana.org/assignments/media-types/), standards tree, [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838#section-5.2.1).
- **Eligibility:** The OpenID Foundation has been an [IESG-recognised](https://www.iana.org/assignments/iesg-recognized-organizations/) standards-tree registrant since 2022-10-07.
- **Process:**
  - Provisional standards-tree registration (RFC 6838 Section 5.2.1) needs only the media type names and the organization's contact details. Email them to iana@iana.org. IANA lists them in the [Provisional Standard Media Type Registry](https://www.iana.org/assignments/provisional-standard-media-types/) with no expert review.
  - Full registration uses the [media types form](https://www.iana.org/form/media-types) and Expert Review. Posting the templates to media-types@iana.org first is encouraged.
  - OpenID Federation registered its `+jwt` types in full against Implementer's Draft 4.
- **Status:** Not started.

### JWT claims

- **Planned request:** `dwk` (OpenID Signature Keys), `aauth` (AAuth Protocol), `tenant` (OpenID Connect Enterprise Extensions) and `login_hint` (AAuth Protocol, resource token), in one email. The same email asks for `session_expiry` and `aud_sub` from OpenID Connect Enterprise Extensions. The AAuth-specific claims below would become members of `aauth`.
- **Values in the draft 00 specs:**
  - AAuth Protocol: `dwk`, `ps`, `agent_jkt`, `parent_agent`, `presented_jti`, `mission_s256`, `account`, `interaction`.
  - AAuth Budgets: `budget`, `budget_consumed`.
  - AAuth R3: `r3_uri`, `r3_s256`, `r3_granted`, `r3_per_call`.
  - AAuth Events: `eid`, `max_uses`, `body_s256`.
- **Prerequisites:**
  - `dwk`: OpenID Signature Keys draft 01 adds the registration ([signature-keys#54](https://github.com/openid/signature-keys/issues/54), [signature-keys#55](https://github.com/openid/signature-keys/pull/55), publication [publication#229](https://github.com/openid/publication/pull/229)). AAuth Protocol then drops `dwk` from its own table.
  - `aauth`: the WG agrees to the change and AAuth Protocol defines the claim.
  - `login_hint`: AAuth Protocol registers it as a top-level claim.
  - `tenant`: the OpenID Connect WG agrees. Its change controller is the Artifact Binding Working Group.
- **Registry:** [JSON Web Token Claims](https://www.iana.org/assignments/jwt/), [RFC 7519 Section 10.1](https://www.rfc-editor.org/rfc/rfc7519#section-10.1).
- **Process:**
  - Email jwt-reg-review@ietf.org with the subject "Request to register claim: <name>". The review period is three weeks.
  - The designated experts may approve before the specification is published, once they are satisfied it will be. They notify IANA.
  - Requests undecided after 21 days can be raised with iesg@ietf.org.
- **Status:** Email drafted, not sent.

### `AAuth` HTTP authentication scheme

- **Values:** `AAuth` (AAuth Protocol).
- **Registry:** [HTTP Authentication Schemes](https://www.iana.org/assignments/http-authschemes/), [RFC 9110 Section 16.4.1](https://www.rfc-editor.org/rfc/rfc9110#section-16.4.1).
- **Process:** IETF Review. Only an IETF-stream RFC can register a value, so an OpenID Foundation spec cannot. There is no provisional status.
- **Options:**
  - A short IETF-stream document (WG-adopted or AD-sponsored) that registers `AAuth` and references AAuth Protocol.
  - Drop the IANA request from AAuth Protocol and use the scheme unregistered.
- **Related:** [openid/aauth#7](https://github.com/openid/aauth/issues/7) proposes sending `WWW-Authenticate: AAuth` on 401 responses.
- **Status:** Needs a WG decision.

### `openid` URN namespace

- **Values:** The `openid` namespace identifier (NID).
  - AAuth R3 and AAuth Events use `urn:openid:aauth:vocabulary:*`.
  - OpenID Signature Keys uses `urn:openid:sk:sig-error:*` and `urn:openid:sk:jkt:*`.
- **Registry:** [URN Namespaces](https://www.iana.org/assignments/urn-namespaces/), [RFC 8141](https://www.rfc-editor.org/rfc/rfc8141#section-6).
- **Process:**
  - Formal NIDs use Expert Review. Send the RFC 8141 Appendix A template to urn@ietf.org, revise, then request registration from IANA.
  - RFC 8141 Section 6.3 offers a fast track for a recognized standards development organization. The SDO decides when to ask IANA, and list review is advisory.
  - There is no reservation mechanism.
- **Registrant:** The NID would cover all of the OpenID Foundation, so the Foundation, not the WG, would register it.
- **Alternative:** Replace the URNs with https URIs under openid.net, as SSF and CAEP do for event types. RFC 9457 Section 4 prefers resolvable URIs for problem types, which covers the `sig-error` values.
- **Status:** Open with the OpenID Foundation.

### Spec changes needed before a request

- **`jkt-s256+jwt` and `jkt-s512+jwt`** (OpenID Signature Keys): defined as JWT `typ` values but not registered as media types. Add them to the Signature Keys IANA section, then register them with the other media types.
- **`dwk`:** defined by OpenID Signature Keys but registered by AAuth Protocol. Signature Keys draft 01 adds the registration; AAuth Protocol still needs to drop it.
- **`tenant` and `login_hint`:** carried as claims in AAuth tokens but not in the JWT Claims registry.
  - `tenant` comes from OpenID Connect Enterprise Extensions, whose IANA section is not yet written. Enterprise Extensions should add the registration.
  - `login_hint` is in the resource token only, and is registered only as an OAuth authorization request parameter. AAuth Protocol should add it to its JWT Claims Registrations.

## OpenID Foundation registries

These are maintained by the OpenID Foundation, not IANA, and need no reservation. The Foundation needs to create them and decide where they live and who the designated experts are.

| Registry | Established by | Values registered by other specs |
|---|---|---|
| AAuth Requirement Value | AAuth Protocol | |
| AAuth Capability Value | AAuth Protocol | `budget` (AAuth Budgets) |
| AAuth Platform Value | AAuth Protocol | |
| AAuth Access Mode Value | AAuth Protocol | `per-call` (AAuth R3) |
| AAuth R3 Vocabulary | AAuth R3 | |
| Signature-Key Scheme | OpenID Signature Keys | |
| Signature Error Code | OpenID Signature Keys | |
