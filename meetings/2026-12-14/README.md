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

- Name (Organization)

### Discussion

#### Topic

Summary of the discussion.

### Decisions

- Decision. Issue or pull request, if any.

### Action items

- [ ] Owner: action. Issue, if any.
