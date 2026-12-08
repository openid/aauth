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



- Dick Hardt (Hellō)
- Mike Leszcz (OIDF)
- Heather Flanagan (Spherical Cow Consulting)
- Victor Sizaret (StarkWare)
- Akash Balasubramani (StarkWare)
- Rakesh Gohel (Juteq)
- Denis Gerić
- Jim Richards (ONEPROOF)
- Ben Curtis
- Kellen Carl
- Rocio Aramberri (Zapier)
- Megha Rastogi
- David Van Bruwaene (Asenion)
- Omar Zamani
- Christian Eloysio
- Rish Mehta
- Marc Molas (MintID)
- Anant Wairagade
- Sanjay Dalal (channelseal)
- Lodewijk Pessers (TYTLE, PARTOU)
- Richard Yolland (Altimist Ltd)
- King Yew Choo (True Primary)
- Thomas Wiśniewski (Entrust, observer)
- Aarik Gulaya
- Flemming Andreasen (Cisco Systems)
- Amit Sinha (ANA)
- Andrii Deinega (independent)
- Michael Krotscheck (not affiliated)
- Stephane Gervais (ID4US)
- Joseph Holsten (independent)
- Debbie Bucci (independent)
- Thilina Senarath (Choreo Labs)
- Bjorn Hjelm
- Tom Jones (independent)
- Eric Leleu (Gravitee)
- Atul Goyal (MongoDB)
- Avinash Velecheti
- Ash Hammond
- Hiram Gonzalez (Rula)
- Ambrish Tyagi (Rivo)
- Ranga Vinjamuri (Yasas Technologies)
- Joshua Gay (sidecat.ai)
- Govindaraj Palanisamy (independent)
- Jonathan Enudeme
- Alex Babeanu (Indykite)
- Rouven Heck
- Hannes
- David Cowden
- David Croston
- Debayan Basu
- Igor Yarkov
- Yuu Kikuchi
- Jiahui Miao
- Alvaro Inckot
- Dick Brooks
- Sam Heilbron
- Ahmed Magdt
- Esteban Hernández

### Discussion

#### Meeting time and co-chair

King Yew Choo asked whether the meeting time was settled. Dick said the alternate time proposed on the list should have been on the agenda and can be discussed further. Christian Posta was not on the call, so his appointment as co-chair was deferred.

#### AAuth Bootstrap

Dick explained that bootstrap covers how an agent gets its initial agent token from its agent provider. The two are usually part of the same system, so there is little interop need, and the document is guidance rather than a specification. Eric Leleu asked whether anything in bootstrap affects protocol interop; Dick said no. Andrii Deinega said bootstrap should stay underspecified because platforms differ too much, with at most one simple case for interop testing; he also raised reattestation, as SPIFFE does for workloads. Denis Gerić and King Yew Choo supported adoption; King noted that for payments a hardware-held agent key matters. Thilina Senarath noted that desktop, mobile and workload bootstrap differ. Ben Curtis suggested voting with thumbs-up reactions in chat, which the group used. Joshua Gay noted in chat that the protocol expects the key-refresh ceremony (jkt-jwt) but only the bootstrap guide defines it, which leaves open whether that ceremony is normative.

(see chat voting results below)

#### AAuth Protocol PQC updates

Dick summarized that the NSA deprecated the smaller elliptic curve algorithms, a new IETF draft deprecates them from JOSE and COSE, RSA is not deprecated, and ML-DSA is the readily available post-quantum algorithm. ML-DSA keys and signatures are large, and much infrastructure caps headers at 8K (NGINX, Apache, Jetty) or 16K total (Node). The proposal replaces Ed25519 as minimum to implement with ML-DSA-65 for long-lived keys that sign tokens and RS256 for short-lived agent keys, which keeps signature headers under 8K. Recipients would list supported algorithms in preference order, and the signer uses the first one it supports, so the ecosystem can migrate without a spec change. ML-DSA-65 was chosen over ML-DSA-44 because the macOS Secure Enclave, iOS and Android do not support ML-DSA-44, and several new standards set 65 as the floor.

Mike Krotscheck and Akash Balasubramani asked about Falcon and SLH-DSA, with SLH-DSA as a hash-based backup to lattice-based ML-DSA. Dick said algorithm negotiation already allows other algorithms; the minimum to implement is only for interop. In chat, Hannes noted that SLH-DSA has large signatures and keys, FN-DSA (Falcon) is not finished ([draft-ietf-cose-falcon](https://datatracker.ietf.org/doc/draft-ietf-cose-falcon/)), and ML-DSA in TPMs is only now emerging. Govindaraj Palanisamy supported the proposal, noted ML-DSA-65 support in sealed TPMs on edge devices, and asked for a key rotation policy for long-lived keys. Dick agreed the spec should recommend rotation. Mike asked whether picking 65 would become a de facto floor elsewhere. In chat, Kellen Carl raised NIST guidance to move off RSA and ECC by 2030, Rouven Heck suggested waiting 2–4 weeks for industry statements, Sanjay Dalal supported RS256 for agent keys and asked about an Accept-like header for supported algorithms, Andrii noted that Java 21 lacks ML-DSA, and Christian Eloysio suggested a later high-assurance profile, as FAPI is for OAuth. Tom Jones questioned key rotation for agents, since agents are short-lived.

#### keys_uri

Some OpenID Connect clients break when ML-DSA keys are added to a `jwks_uri` key set, and Google has said it cannot add them. Dick proposed a new `keys_uri` metadata parameter, described in [OpenID Signing Key and Algorithm Negotiation](https://dickhardt.github.io/oskan/main.html), with stricter parsing, required `alg` and `kid`, and a GREASE entry. The OpenID Connect WG will discuss it on Thursday, and AAuth would follow its outcome. This is a breaking change for existing deployments.

#### AAuth Missions

Dick asked whether to factor missions out of AAuth Protocol into a separate document, since there is little deployment experience with missions and the core document should not be held up. Aarik Gulaya supported factoring out because missions need more specification and interact with supervision and budgets. Rakesh Gohel asked about administration of organizational agents; Dick said that is independent of missions. Dick explained that the mission identifier ties together all calls for one task and gives the context needed for authorization decisions. He also floated adding a workflow concept: a repeatable pattern, where a mission is a one-off. The chat vote was sent as a direct message by mistake and reposted at the end of the call. Chat comments were split; most favored keeping missions in the protocol. Many comments also called out that missions are currently underspecified.

#### Agent binding and subagents

Govindaraj asked how an agent, and the subagents it spawns, are bound to a user. Dick explained that the person server binds an agent instance to the person. The spec has one level of subagents and no grandchildren, and the parent agent requests tokens for its subagents. Govindaraj raised transaction tokens; Dick said they are not part of AAuth and asked for the required properties and any gap.

#### Budgets and key rotation

King asked whether a paid request that outlives a one-hour agent key looks like a new request after key rotation. Dick said rotation does not change the agent identifier, and payment should attach to using a token, not issuing one. In chat, King proposed for the next call that Budgets §12.3 allow an early retry when an Idempotency-Key guarantees one hold and one charge ([worked example](https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000034.html)).

#### Other

Issues #1, #7 and #8 were not reached. A disruptive participant was removed and reported.

### Decisions

- AAuth Bootstrap Guidance is adopted as a working-group guidance document (chat vote: 19 for the WG, 6 for aauth.dev).
- AAuth Bootstrap Guidance stays in one file (chat vote: 17 to keep one file, 2 to break it up).
- No objection on the call to ML-DSA-65 and RS256 as minimum to implement. To be confirmed on the mailing list.
- Factoring out missions. Will keep in AAuth Protocol for now as we discuss what should be factored out.

### Action items

- [ ] Dick: replace Ed25519 in AAuth Protocol with ML-DSA-65 for long-lived keys and RS256 for agent keys as minimum to implement, and require supported algorithms to be listed in preference order.
- [ ] Dick: add a key rotation recommendation for long-lived keys.
- [ ] Dick: track the OpenID Connect WG discussion of `keys_uri` and follow it in AAuth.
- [ ] Dick: bring AAuth Bootstrap Guidance into the working group.
- [ ] Dick: put missions and King's Budgets §12.3 proposal on the 2026-12-14 agenda.
- [ ] Dick: send the summary and minutes to the list.
- [ ] Govindaraj Palanisamy: review the AAuth docs for gaps in agent and subagent binding and post to the list.
