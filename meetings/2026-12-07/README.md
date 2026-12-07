# AAuth WG Meeting: 2026-12-07

Monday, December 7, 2026, 10:00–11:00 Pacific, by Zoom. Joining details are in
the [calendar event](https://openid.github.io/aauth/).

## Agenda

1. Welcome. Reminder of the
   [IPR Contribution Agreement](https://openid.net/intellectual-property/)
   and the [Code of Conduct](../../CODE_OF_CONDUCT.md)
2. Add name to Zoom chat
3. Agenda review
4. Christian Posta as co-chair
5. Decision - AAuth Bootstrap [1]
   a. split into desktop, mobile, workload
   b. web - is it viable?
6. AAuth Protocol PQC Updates [2]
   - Propose ML-DSA-65 for all token signing (long lived public keys)
   - Propose RS256 for agent keys (short lived internal keys)
   - 4607 bytes for jwks_uri, 5778 bytes jwt
7. s/jwks_uri/keys_uri/
   - OpenID Signing Key and Algorithm Negotiation [3]
8. AAuth Missions
   - Keep missions in AAuth Protocol, or factor out to AAuth Missions?
9. Issues
   - https://github.com/openid/aauth/issues/1
   - https://github.com/openid/aauth/issues/7
   - https://github.com/openid/aauth/issues/8
10. Any other business
11. Next meeting: 2026-12-14

## Materials

[1] AAuth Bootstrap Guidance https://www.ietf.org/archive/id/draft-hardt-aauth-bootstrap-02.html
[2] https://claude.ai/artifact/Gwkp9NdFTbjsNqBuhSvzqU
[3] https://dickhardt.github.io/oskan/main.html

### Specifications

| Specification | Repository | Editor's Copy |
|---|---|---|
| OpenID Signature Keys 1.0 | [openid/signature-keys](https://github.com/openid/signature-keys) | [html](https://openid.github.io/signature-keys/main.html) |
| AAuth Bootstrap 1.0 | [openid/aauth-bootstrap](https://github.com/openid/aauth-bootstrap) | ---- |
| AAuth Protocol 1.0 | [openid/aauth-protocol](https://github.com/openid/aauth-protocol) | [html](https://openid.github.io/aauth-protocol/main.html) |
| AAuth Budgets 1.0 | [openid/aauth-budgets](https://github.com/openid/aauth-budgets) | [html](https://openid.github.io/aauth-budgets/main.html) |
| AAuth Events 1.0 | [openid/aauth-events](https://github.com/openid/aauth-events) | [html](https://openid.github.io/aauth-events/main.html) |
| AAuth Rich Resource Requests (R3) 1.0 | [openid/aauth-r3](https://github.com/openid/aauth-r3) | [html](https://openid.github.io/aauth-r3/main.html) |
| AAuth Supervision 1.0 | [openid/aauth-supervision](https://github.com/openid/aauth-supervision) | [html](https://openid.github.io/aauth-supervision/main.html) |



## Minutes

Created by Granola and reviewed by the chairs.
[Posted to the mailing list](https://lists.openid.net/pipermail/openid-specs-aauth/).

### Attendees

- Name (Organization)

### Discussion

#### Topic

Summary of the discussion.

### Decisions

- Decision. Issue or pull request, if any.

### Action items

- [ ] Owner: action. Issue, if any.
