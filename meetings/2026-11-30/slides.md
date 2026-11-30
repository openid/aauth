---
marp: true
size: 16:9
paginate: true
title: AAuth WG kickoff, November 30, 2026
footer: OpenID Foundation AAuth WG · November 30, 2026
style: |
  :root {
    --ink: #16202b;
    --muted: #5b6875;
    --rule: #d5dbe1;
    --accent: #c2410c;
    --paper: #fbfaf7;
  }
  section {
    font-family: "Helvetica Neue", Helvetica, Arial, "Liberation Sans", sans-serif;
    background: var(--paper);
    color: var(--ink);
    font-size: 29px;
    line-height: 1.36;
    padding: 52px 72px 72px;
    display: flex;
    flex-direction: column;
    place-content: normal;
    justify-content: flex-start;
  }
  h1 {
    font-size: 44px;
    font-weight: 700;
    letter-spacing: -0.01em;
    margin: 0 0 26px;
    padding-bottom: 14px;
    border-bottom: 3px solid var(--accent);
    color: var(--ink);
  }
  h2 { font-size: 30px; color: var(--muted); font-weight: 500; margin: 0 0 10px; }
  strong { color: var(--ink); }
  a { color: var(--accent); text-decoration: none; }
  ul, ol { margin: 0; padding-left: 1.1em; }
  li { margin: 0 0 9px; }
  li li { font-size: 0.9em; margin-bottom: 4px; color: var(--muted); }
  section table { display: table; font-size: 25px; border-collapse: collapse; width: 100%; margin: 4px 0 14px; }
  section table th { text-align: left; color: var(--muted); font-weight: 600; background: transparent !important; border: 0 !important; border-bottom: 2px solid var(--ink) !important; padding: 6px 14px 6px 0; }
  section table td { border: 0 !important; border-bottom: 1px solid var(--rule) !important; padding: 8px 14px 8px 0; background: transparent !important; }
  section table tr { background: transparent !important; border: 0 !important; }
  code { background: #eef0f2; color: var(--ink); padding: 1px 6px; border-radius: 4px; font-size: 0.88em; }
  footer { color: var(--muted); font-size: 15px; left: 72px; }
  section::after { color: var(--muted); font-size: 15px; right: 72px; }
  section.title { justify-content: center; }
  section.title h1 { font-size: 64px; border: 0; margin-bottom: 8px; padding: 0; }
  section.title h2 { font-size: 32px; }
  section.title p { color: var(--muted); font-size: 24px; margin-top: 36px; }
  section.divider { justify-content: center; background: var(--ink); color: #fff; }
  section.divider h1 { color: #fff; border-color: var(--accent); font-size: 56px; }
  section.divider p, section.divider li { color: #c9d1d9; }
  section.divider footer, section.divider::after { color: #8b97a3; }
  section table td:first-child { white-space: nowrap; }
  section.dense table { font-size: 22px; }
  section.dense table td { padding: 5px 14px 5px 0; }
  section.dense .note { margin-top: 8px; font-size: 20px; }
  section.dense p { margin: 0 0 6px; }
  section.section { justify-content: center; align-items: center; text-align: center; background: var(--ink); color: #fff; }
  section.section h1 { font-size: 72px; border: 0; margin: 0; padding: 0; color: #fff; }
  section.section p { color: #c9d1d9; font-size: 26px; margin: 22px 0 0; }
  section.section footer, section.section::after { color: #8b97a3; }
  section.tight { font-size: 26px; }
  section.tight li { margin-bottom: 4px; }
  section.tight p { margin: 0 0 6px; }
  section.tight h1 { margin-bottom: 16px; }
  section.fine { font-size: 24px; line-height: 1.32; }
  section.fine h1 { margin-bottom: 14px; }
  section.fine li { margin-bottom: 5px; }
  section.fine p { margin: 0 0 9px; }
  .note { color: var(--muted); font-size: 22px; margin-top: 18px; }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 44px; }

---

<!-- _class: title -->
<!-- _paginate: false -->

# AAuth Working Group

## Kickoff meeting

Monday, November 30, 2026 · 10:00 PST · 18:00 UTC

Meeting Chair: Dick Hardt

---

# Note Really Well

By attending or participating, you are subject to the OpenID Foundation policies in effect:

All policies: [openid.net/policies](https://openid.net/policies/)

- **Antitrust Policy**
- **Code of Conduct:** 
  - act with integrity
  - treat others with respect
  - focus on technical merit
- **IPR Policy:** only Contributors take part in the work


<p class="note">Contribution Agreement: <a href="https://openid.net/intellectual-property/">openid.net/intellectual-property</a>. Select "All WGs" or the AAuth WG.</p>

---

# Attendance

- Add your name and affiliation, if any:

  **[hackmd.io/@dickhardt/H1KDSQcymx/edit](https://hackmd.io/@dickhardt/H1KDSQcymx/edit)**

- The list goes into the minutes

---

<!-- _class: tight -->

# Kickoff Meeting Context

- **Purpose:** develop the AAuth specifications and other work within the charter

- **Notes:** Chair is using Granola to take the official notes

- **In scope today**

  - Background on AAuth, processes
  - The four decisions noticed on November 10
  - Related work and roadmap discussion

- **Out of scope today**

  - Whether this WG should be created
  - Design changes to the drafts: file issues after adoption and repos created
  - Learning AAuth and implementation help
    - [aauth.dev](https://www.aauth.dev)
    - [community Slack](https://aauth.dev/slack)
    - Q: **Interest in more office hours?**

---

# Introductions

<div class="cols">
<div>

**Staff**

- OpenID Foundation

**Proposers**

- Dick Hardt
- Wayne Chang
- Jared Hanson
- Karl McGuinness
- Christian Posta

</div>
<div>

**Major contributors**

- Who is on the call?

</div>
</div>

---

<!-- _class: section -->

# AAuth So Far

---

# AAuth: August 2025

- LinkedIn post: [OAuth is not a good fit for MCP](https://www.linkedin.com/posts/dickhardt_mcp-oauth-ai-activity-7358178115673616384-RKzc)
- Presented to the OIDF [AI Identity Management Community Group](https://openid.net/cg/artificial-intelligence-identity-management-community-group/)

---

# AAuth: October 2025

- Brainstorm with Karl McGuinness on agent authorization 
- First thoughts on AAuth at the [Agentic Internet Workshop I](https://agenticinternetworkshop.org/)
- First write-up sent to Karl McGuinness and Jared Hanson
- Discuss generalized http message signing keys with Thibault Meunier, co-author of [Web Bot Auth](https://datatracker.ietf.org/wg/webbotauth/about/)

---

# AAuth: November 2025

Major rework. The first draft in the [repository](https://github.com/dickhardt/AAuth):

- Three parties: agent, resource, auth server
- Three proof-of-possession tokens: agent token, resource token, auth token
- HTTP Message Signatures on every request
- Graduated requirements from a resource: pseudonym, identity, auth token
- Deferred responses: `202` and polling, with an interaction code for the person
- No authorization code, no refresh token
- [Signature-Key](https://github.com/dickhardt/signature-key) factored out and co-authored with Thibault Meunier

---

# AAuth: December 2025

- Multi-hop and user interaction added
- Presented at apidays Paris
- Introduced to Christian Posta

---

# AAuth: January 2026

- Christian Posta writes the first implementation
- [Signature-Key](https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key/) published as an IETF draft to httpbis WG

---

# AAuth: February 2026

- Met with Wayne Chang and others at the FIDO meeting in Paris
- Christian Posta: [Deep Dive AAuth: Identity and Access Management for AI Agents](https://blog.christianposta.com/exploring-aauth-agent-auth-identity-and-access-management-for-ai-agents/)

---

# AAuth: March 2026

- Karl McGuinness publishes [Mission-Bound OAuth](https://mcguinness-blog.pages.dev/notes/mission-bound-oauth/) and [Mission Architecture on AAuth](https://notes.karlmcguinness.com/notes/mission-architecture-on-aauth/)

---

# AAuth: April 2026

<div class="cols">
<div>

**Missions**

- A Markdown description of what the agent intends to accomplish
- Proposed by the agent, approved by the person
- Identified by the `s256` hash of the approved mission
- Optional

</div>
<div>

**Person server and access server**

- Person server (PS) represents the person. Renamed from mission manager
- Access server (AS) is the resource's side. Renamed from authorization server
- The PS can issue auth tokens directly

</div>
</div>

<p class="note">Also in April: <a href="https://datatracker.ietf.org/doc/draft-hardt-aauth-r3/">R3</a>, <a href="https://datatracker.ietf.org/doc/draft-hardt-aauth-bootstrap/">Bootstrap</a>, four adoption levels. Karl McGuinness: <a href="https://mcguinness-blog.pages.dev/notes/aauth-now-has-a-mission-layer/">AAuth Now Has a Mission Layer</a>. Mark Hendrickson: <a href="https://markmhendrickson.com/posts/know-which-of-your-agents-wrote-what/">Know Which of Your Agents Wrote What</a>.</p>

---

# AAuth: May / June 2026

- **May:** agent provider role
- **May:** Christian Posta: [Exploring AAuth for Agent Identity and Access Management](https://blog.christianposta.com/aauth-full-demo/)
- **June:** interaction relay and call chaining. [Events](https://datatracker.ietf.org/doc/draft-hardt-aauth-events/) draft
- **June:** [Insecure Agents Podcast](https://www.youtube.com/watch?v=pn-m4YJQkqs). Dasith Wijesiriwardena: [The Errand](https://dasith.me/2026/06/10/the-errand-agentic-delegation/)

---

# AAuth: July 2026

<div class="cols">
<div>

- [AAuth Night](https://luma.com/a2h25m60) in San Francisco, during AI Engineer World's Fair
  - Dick Hardt: [What is AAuth?](https://www.youtube.com/watch?v=OLRQBLIWjHA)
  - Karl McGuinness: [Why We Need AAuth](https://www.youtube.com/watch?v=C0jSa8Hf00Q)
  - [Recap](https://www.youtube.com/watch?v=qhiTxkNnxjU)


- Side meeting at IETF 126, Vienna

</div>
<div>

![w:540](aauth-night-july-2026.jpeg)

</div>
</div>

---

# AAuth: August 2026

<div class="cols">
<div>

**Person token**

- Issued by a person server to identify the person an agent acts for
- Issued to one resource, before any authorization exists
- Carries identity and no authorization

</div>
<div>

**[Budgets](https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets/)**

- A ceiling on what an agent may consume at one resource
- In a unit the resource declares
- Carried in the auth token, enforced by the resource

</div>
</div>

---

# AAuth: September 2026

- [Self-Driving Software](https://www.youtube.com/watch?v=kI3YEkWJl60), with Ken Simpson
- Supervisor role named in the Protocol. [Supervision](https://dickhardt.github.io/AAuth/draft-hardt-aauth-supervision.html) draft follows
  - The Supervisor evaluates each act an agent asks its person server to authorize
  - The person by default, or a supervision server the PS consults
  - How it decides is left to implementations

---

<!-- _class: tight -->

# AAuth: October 2026

![bg right:34%](aauth-night-october-2026.jpeg)

- [Presented](https://datatracker.ietf.org/meeting/interim-2026-oauth-06/materials/slides-interim-2026-oauth-06-sessa-aauth-protocol-overview-00) at the IETF OAuth WG interim
- WG [proposed](https://lists.openid.net/pipermail/openid-specs/2026-October/007690.html) by Dick Hardt, Wayne Chang, Jared Hanson, Karl McGuinness and Christian Posta
- [AAuth Night](https://luma.com/insecure-rmm0) in San Francisco, the evening of the AI Security Summit
  - Karl McGuinness: [Why We Need AAuth](https://www.youtube.com/watch?v=y747GBAFMKw)
  - Dick Hardt: [The Future is Supervised](https://www.youtube.com/watch?v=L_Eq9rLMIRA)
  - Eugene Vyborov: [Agent Fleets Authenticate Using AAuth](https://www.youtube.com/watch?v=qVNQWondXIc)
  - Julian Bright: [Introspection demo](https://www.youtube.com/watch?v=82CUVZ1FGcw)
  - Jared Hanson: [Keycard demo](https://www.youtube.com/watch?v=tXB_j1mrebM)
- [WG](https://openid.net/wg/aauth/) approved by the OpenID Foundation

---

# AAuth: November 2026

- IETF HTTP WG recommends HTTP Signature Keys work be here
- Decisions for this meeting [noticed on the list](https://lists.openid.net/pipermail/openid-specs-aauth/2026-November/000003.html)
- First WG meeting (Today!)

---

# AAuth Overview

<p class="note" style="font-size:20px;margin:0 0 6px">Every request is signed with an HTTP Message Signature (RFC 9421). No bearer credentials, no pre-registration.</p>

![w:1060](aauth-roles.svg)

---

<style scoped>table { font-size: 20px; } td, th { padding: 5px 14px 5px 0 !important; white-space: nowrap; }</style>

# AAuth: OSS Implementations (1/2)

| First commit | Repository | What |
|---|---|---|
| Dec 2025 | [christian-posta/aauth-python-library](https://github.com/christian-posta/aauth-python-library) | Python request signing and verification |
| Jan 2026 | [christian-posta/aauth-full-demo](https://github.com/christian-posta/aauth-full-demo) | A2A multi-agent flow with Keycloak and user consent |
| Feb 2026 | [christian-posta/keycloak-aauth-extension](https://github.com/christian-posta/keycloak-aauth-extension) | Keycloak SPI |
| Feb 2026 | [aauth-dev/packages-js](https://github.com/aauth-dev/packages-js) | TypeScript SDK for agents and MCP servers |
| Apr 2026 | [christian-posta/aauth-person-server](https://github.com/christian-posta/aauth-person-server) | Person server with missions |
| Apr 2026 | [christian-posta/extauth-aauth-resource](https://github.com/christian-posta/extauth-aauth-resource) | Envoy / agentgateway ext-authz resource |
| Apr 2026 | [aauth-dev/whoami](https://github.com/aauth-dev/whoami) | Identity claims resource |
| Apr 2026 | [aauth-dev/dotnet-samples](https://github.com/aauth-dev/dotnet-samples) | .NET SDK and samples |
| May 2026 | [christian-posta/aauth-go-library](https://github.com/christian-posta/aauth-go-library) | Go request signing and verification |

---

<style scoped>table { font-size: 20px; } td, th { padding: 5px 14px 5px 0 !important; white-space: nowrap; }</style>

# AAuth: OSS Implementations (2/2)

| First commit | Repository | What |
|---|---|---|
| Jun 2026 | [aauth-dev/proxy](https://github.com/aauth-dev/proxy) | The user's AAuth agent as an MCP server |
| Jul 2026 | [aauth-dev/aauth-go](https://github.com/aauth-dev/aauth-go) | Go SDK: agent, AP, PS, AS, resource |
| Jul 2026 | [sidecat-dev/aauth-go (GitLab)](https://gitlab.com/sidecat-dev/aauth-go) | Go library, every role |
| Aug 2026 | [regent-protocol/regent-httpsig](https://github.com/regent-protocol/regent-httpsig) | Python resource-side verification and budgets metering |
| Oct 2026 | [xmuruaga/aauth-supervision-server](https://github.com/xmuruaga/aauth-supervision-server) | Supervision server for Supervision -00 |
| Oct 2026 | [introspection-org/introspection-js-sdk](https://github.com/introspection-org/introspection-js-sdk) | JS resource library and person server |
| Oct 2026 | [sidecat-dev/aauth-rust (GitLab)](https://gitlab.com/sidecat-dev/aauth-rust) | Rust crates, every role including supervision server |
| Oct 2026 | [sidecat-dev/aauth-conformance (GitLab)](https://gitlab.com/sidecat-dev/aauth-conformance) | Conformance suite |
| Nov 2026 | [malach-it/kagome](https://github.com/malach-it/kagome/pull/29) | Signature validation in a proof-of-concept AS |

---
<!-- _class: section -->


# Contributor Poll


---

<!-- _class: section -->

# OpenID Standardization Process

---

# OpenID Standardization Process: who decides

- **Contributor:** has signed the IPR Contribution Agreement for this WG. Only Contributors take part in decisions
- **Active Contributor:** a Contributor who has posted to the list in the past year. Sets quorum for core decisions
- **Core decisions:** Scope, Editors, adopting and advancing drafts
  - 14 days' notice
  - Consensus of a Supermajority (two-thirds) of Contributors
- **Non-core decisions:** draft revisions, logistics, administration
  - No notice; majority of those expressing an opinion
- **Consensus** is not unanimity. Silence after notice may be read as assent

<p class="note">OpenID Process Document §3.3, §4.4, §4.7, Table 2</p>

---

<!-- _class: tight -->

# OpenID Standardization Process: Contributions

- A **Contribution** is anything a Contributor submits to the WG for a specification
- Sign the IPR Contribution Agreement for this WG before contributing
- **Mailing list** (openid-specs-aauth): proposals, discussion, notice of core decisions
- **GitHub issues** (openid/aauth): problems and proposed changes
- **GitHub PRs:** specification text; Editors merge
- **Weekly Zoom calls:**
   - Issues that need live discussion
   - Presentations by Contributors
   - Design discussions
   - What is said becomes a Contribution when recorded in the minutes

Q: **Does this time work well enough?**

<p class="note">OpenID IPR Policy, definition of Contribution</p>

---

# OpenID Standardization Process: stages

| Stage | How a draft gets there |
|---|---|
| **Contribution** | Submitted by a Contributor | 
| **Work Group Draft** | WG core decision | 
| **Implementers Draft** | WG recommends; 45-day public review; member vote | 
| **Final Specification** | WG recommends; 60-day public review; member vote | 

- A Final Specification may require multiple Implementers Drafts
- There may be breaking changes between Implementers Drafts

---

<!-- _class: dense -->

# OpenID Standardization Process: timeline

From Work Group Draft to Implementers Draft:

| Step | Who | Time |
|---|---|---|
| **WG decision** to recommend (core) | Contributors | 14 days' notice, then consensus at a meeting or a 7-day electronic vote |
| **Public review** | Members and public | 45 days |
| **Board consideration** | Board | Within the first 30 days of review |
| **Member vote** | OIDF members | 14 days: opens 7 days before review ends, closes 7 days after |
| **Published** as Implementers Draft | Secretary | After the vote |

<p class="note">About 10 weeks end to end.</p> 
<p class="note">A Final Specification follows the same steps with a 60-day review, about 12 weeks.</p>

---

<!-- _class: section -->

# Decisions

Editors and Chairs · WG Scope · Adopt WG Drafts · AI-assisted Contributions 

Noticed on the list November 10, 2026

---

# Decision: Editors and Chairs

- **Editor & Chair:** Dick Hardt
- **Co-chairs:** selected by the WG
  - We work together for a few meetings first, so the group can see who it wants running its process
  - Proposed: selection by the end of the year

---

<!-- _class: fine -->

# Decision: WG Scope

The scope of the working group includes:

- **Agent identity.** Identifying agents and the providers that issue their identity, with proof of possession on every request and no pre-registration or shared secrets.
- **Person identity.** Asserting to a resource which person or organization an agent acts for, building on OpenID Connect and other OpenID Foundation specifications.
- **Authorization.** Requesting, granting, and presenting access to resources, from decisions on identity alone to policy decisions by a resource's access server across trust domains.
- **Agent governance.** Missions, and the person's consent to and oversight of what an agent does.
- **Delegation.** Agents acting through other agents and through resources that act as agents.
- **Discovery and trust.** Metadata, key discovery, and binding keys and metadata to entities.
- **Events and lifecycle.** Asynchronous delivery to agents, and token expiry and revocation.
- Conformance and compliance testing for each role.
- Security and privacy considerations for all of the above.

---

# Decision: WG Scope

Out of scope:

- How a person server or supervisor decides whether to approve a request.
- How a person server authenticates or identity-proofs the person.
- Agent runtime and model behavior.
- Payment protocols.
- Changes to OAuth 2.0, OpenID Connect, or HTTP Message Signatures (RFC 9421).

<p class="note">Text: section (iii) of the <a href="https://github.com/openid/aauth/blob/main/charter.md#iii-scope">charter</a>. Bold added.</p>


---

# Decision: Adopt WG Drafts

| Draft | Contribution |
|---|---|
| **OpenID Signature Keys** | draft-hardt-httpbis-signature-key |
| **AAuth Protocol** | draft-hardt-oauth-aauth-protocol |
| **AAuth Budgets** | draft-hardt-aauth-budgets |
| **AAuth Rich Resource Requests (R3)** | draft-hardt-aauth-r3 |
| **AAuth Events** | draft-hardt-aauth-events |
| **AAuth Supervision** | draft-hardt-aauth-supervision |

- Existing editorial / clarifying issues will be applied
- Drafts updated for OpenID Foundation format and IANA
- Each adopted draft moves to its own repository under github.com/openid

---

<!-- _class: fine -->

# Decision: AI-assisted Contributions (1/2)

**From the proposed AI Assistance section of `CONTRIBUTING.md`**


The AAuth Working Group is agent native. Agents take its meeting notes, and contributors may use agents in their work on the group's repositories. Contributors are responsible for everything they submit, however it was produced.

**Meeting notes**

An AI note-taking service operated by the chairs creates the official notes for each meeting. The working group will start with Granola, and may later use a similar service. The chairs review the notes before they are published in the meeting's folder in `meetings/` and on the mailing list. Each set of minutes states which service created it. Transcripts are not published.

Corrections are made as pull requests against the published minutes. Corrected minutes are posted to the mailing list.

Participants MUST NOT bring their own AI note-taking or transcription tools to meetings.

---

<!-- _class: fine -->

# Decision: AI-assisted Contributions (2/2)

**Mailing list**

Messages to the mailing list MUST be written and sent by a human contributor. Mailing list posts determine Active Contributor status and are the record for working group decisions under the OpenID Foundation Process Document. AI tools MAY be used to polish a message. They MUST NOT send messages or reply on a contributor's behalf.

**GitHub**

Agentic tools MAY be used to create and manage issues and pull requests. The contributor whose account the tool acts under is the contributor of record and MUST have signed the IPR Contribution Agreement.

The chairs and editors MAY close, without further review, any issue or pull request that its contributor has not reviewed or cannot explain.

<p class="note">Text: proposed AI Assistance section of <code>CONTRIBUTING.md</code></p>

---

<!-- _class: section -->

# Related Work

---

# AB/Connect WG

- **OpenID Connect Enterprise Extensions**
  - Basis for the `tenant` claim
- **OpenID Federation Well-Known Binding**
  - Binds `.well-known` documents and JWKS to an OpenID Federation entity
  - Call for adoption in AB/Connect - if contributor, voice support!

---

# AAuth Bootstrap

- Informational: how an agent provider enrolls agents and issues agent tokens
- Bootstrap process is platform specific
- [draft-hardt-aauth-bootstrap](https://datatracker.ietf.org/doc/draft-hardt-aauth-bootstrap/)

- Q: **Should we have an informational bootstrap document,<br> or standardize bootstrap?**

---

<!-- _class: section -->

# Proposed Next Steps

---

# December 2026 Meetings

- Significant implementation experience already
  - OpenID Signature Keys
  - AAuth Protocol
  - AAuth Budgets

- Q: Keep existing structure / refactor?
- Q: Align on remaining issues to become Implementers Drafts?

---

# January 2027 Meetings

- AAuth Rich Resource Requests (R3)
  - Some implementation experience

- To Follow
  - AAuth Events?
  - AAuth Supervision?
  - AAuth Bootstrap?

---

<!-- _class: section -->

# Any Other Business?

---

<!-- _class: title -->

# Next meeting

## Monday, December 7, 2026 · 10:00 Pacific / 18:00 UTC 

- Repo: github.com/openid/aauth
- List: openid-specs-aauth@lists.openid.net

