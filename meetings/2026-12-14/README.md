# AAuth WG Meeting: 2026-12-14

Monday, December 14, 2026, 10:00–11:00 Pacific, by Zoom. Joining details are in
the [calendar event](https://openid.github.io/aauth/).

## Agenda

1. Welcome. Reminder of the
   [IPR Contribution Agreement](https://openid.net/intellectual-property/)
   and the [Code of Conduct](../../CODE_OF_CONDUCT.md)
2. Agenda review
3. Registrations [1]
   - http fields, .well-known, aauth uri
   - register aauth object vs individual claims => aauth object
4. PQC in AAuth and OpenID Signature Keys
   - Persistent and disposable keys
      - disposable: generated for one binding, never reused, binding ends within 24h
      - persistent: everything else (published keys, and identifier keys
        such as the jkt-jwt enclave key or a reused hwk key)
      - classified by use, not scheme (a one-time hwk key is disposable)
      - persistent keys SHOULD or MUST be PQC? Transition period?
      - disposable keys MAY be classical
      - who detects key reuse: in AAuth, the PS (30-day thumbprint retention)
   - Algorithms
      - verifiers MUST support: RS256, ML-DSA-44, ML-DSA-65, ML-DSA-87
        - later: FN-DSA-512, FN-DSA-1024 (FIPS 206 and draft-ietf-cose-falcon)
        - any deprecated is dropped from MUST
      - signing MTI is at least one above
      - RSA modulus at least 2048 per JOSE
      - follow the JOSE registry for when to support, deprecate and prohibit
        - may disposable keys keep a deprecated algorithm?
   - Negotiation
      - Accept-Signature-Alg: order is preference, clients SHOULD follow it
      - can vary by scheme (e.g. RS256 under jwt, ML-DSA-65 under jwks_uri)
      - AAuth accept_disposable_key_algs metadata
   - GREASE in jwks_uri
   - Header size constraints
      - requests: 431 handling, no new headers or error codes
         - 8k is widely supported 
      - responses
         - nginx proxy_buffer_size is 4k by default (502); fix with 8k or 16k
         - signed responses: an ML-DSA-65 signature is about 4.4 KB
         - AAuth-Requirement response header carrying the resource token (about 5.3 KB)
5. Human in the loop
   - direct human consent
   - human liveness test 
   - authentication strength 
5. Any other business
6. Next meeting: 2026-12-21

## Materials

[1] [Registrations](../../registrations.md)

## Minutes

Created by Granola and reviewed by the chairs.
[Posted to the mailing list](https://lists.openid.net/pipermail/openid-specs-aauth/).

### Attendees

- Dick Hardt (Hellō)
- Christian Posta (Solo.io)
- Aarik Gulaya
- Andrii Deinega (independent)
- Tom Jones (independent)
- Debbie Bucci (independent)
- Joshua Gay (IEEE SA)
- David Cowden (Runlayer)
- Esteban Hernández
- Michael Good
- Hiram Gonzalez (Rula)
- Flemming Andreasen (Cisco Systems)
- Amit Sinha (ANA)
- Victor Sizaret (StarkWare)
- Sanjay Dalal (channelseal)
- Eric Leleu (Gravitee)
- Ranga Vinjamuri (Yasas Technologies)
- Dmitry Izumskiy (ServiceNow)
- Victor Lu (independent)
- Robert Gallagher (Mastercard)
- Robert Carlson (Shopify)
- Fabio Caldeira (Ozone API)
- Hodari McClain (OIDF)
- Kellen Carl
- Christian Eloysio
- Rish Mehta
- Rouven Heck
- Bjorn Hjelm
- David Croston
- Debayan Basu
- Igor Yarkov
- Yuu Kikuchi
- Zach Gruenberg
- Sunil Soprey
- Avinash Velecheti
- Luis Saiz
- Larry McCay
- Harrison Sheinblatt
- Joseph Shook
- Will Norris
- Greg Keegstra
- Shashvat
- Nov Rosenman
- Sharat Menon
- Srija Reddy Allam
- Ashmita Chakraborty

### Discussion

#### Registrations

Dick has filed IANA requests for the HTTP fields, the .well-known URIs, a link relation for finding an AAuth resource from a web page, and the `aauth` URI scheme. He proposed registering one `aauth` object claim to hold AAuth-specific JWT claims, keeping `dwk`, `tenant` and `login_hint` top level, so new claims don't need IANA. This is a breaking change, grouped with the PQC changes. David Cowden asked about nesting; Dick said object-valued claims were a JWT design goal. Andrii Deinega suggested a version in the `aauth` claim; Dick suggested an ISO date, as MCP uses, in the token rather than a header. Dick has also started an OIDF project to register `urn:openid` and to manage OIDF registries.

#### Threat model

Tom Jones has a threat model for .well-known and will check the specs against it and offered to open an issue for it. Dick said one of the main threats is dependence on WebPKI, which the Well-Known Binding adopted by the OpenID Connect WG last week should help with. Esteban Hernández proposed a standalone AAuth threat model covering interactions between the specs, modeled on RFC 6819. Michael Good offered to help.

#### PQC

Dick proposed that OpenID Signature Keys distinguish persistent keys (published, long-lived) from disposable keys (bound inside a JWT that expires in about an hour). Disposable keys can stay RS256 longer, since breaking RS256 is predicted to take weeks. New metadata would list the algorithms accepted for disposable keys. Verifiers support a broad set and signers at least one, following the JOSE registry. GREASE will be added to key sets. Joshua Gay asked how the new field relates to the existing alg fields; the existing fields cover persistent keys, and the negotiation process needs to be written up. David asked whether the key split is worth the complexity, and whether a cracked disposable key could forge past actions. Dick said disposable keys exist so agents can be created without their own .well-known, not for PQC, and a cracked key is useless once its binding token expires.

#### Response header size

nginx limits response headers to 4K by default, and the AAuth-Requirement header is about 5K. Christian Posta noted that HTTP/2 can negotiate header sizes and that middle boxes will need to adapt for PQC. Proposed that we move forward with current spec and see what breaks.

#### Human in the loop

Aarik Gulaya summarized two issues: Stéphane's, where a resource needs proof that a human approved and not a supervisor, and Alex's, where there is no record of what the human consented to. Dick proposed that a resource can require a human decision, asserted by the person server, optionally with authentication strength or a liveness check. Aarik asked whether a supervisor can tell if a mid-mission change came from a human; Dick said how missions are updated is open, and missions and workflows need separating. Payments were raised in chat; Dick said AAuth treats payments as one kind of agreement and is not a payment protocol.

### Decisions

- Keep AAuth-Requirement in the response header; revisit with deployment experience.
- No objection on the call to a single `aauth` object claim. To be confirmed on the mailing list.

### Action items

- [ ] Dick: write up algorithm negotiation for persistent and disposable keys.
- [ ] Dick: open an issue on response header size.
- [ ] Dick: post to the list on human in the loop.
- [ ] Andrii Deinega: open an issue on a version in the `aauth` claim.
- [ ] Tom Jones: review .well-known security considerations and open an issue.
- [ ] Esteban Hernández: open a threat model issue in the top-level AAuth repo.
- [ ] Michael Good: help Esteban with the threat model.
- [ ] David Cowden: add scenarios, such as non-repudiation, to the threat model.
