# Resources

## Specifications

The working group adopted these drafts on November 30, 2026. Each has its
own repository under the [openid](https://github.com/openid) organization.

| Specification | Scope | Repository | Editor's Copy | Contributed as |
|---|---|---|---|---|
| AAuth Protocol 1.0 | Agent, person, resource, and auth tokens; access modes; missions; PS–AS federation | [openid/aauth-protocol](https://github.com/openid/aauth-protocol) | [html](https://openid.github.io/aauth-protocol/main.html) | [draft-hardt-oauth-aauth-protocol](https://datatracker.ietf.org/doc/draft-hardt-oauth-aauth-protocol/) |
| OpenID Signature Keys 1.0 | The `Signature-Key` header and key discovery that AAuth signs with | [openid/signature-keys](https://github.com/openid/signature-keys) | [html](https://openid.github.io/signature-keys/main.html) | [draft-hardt-httpbis-signature-key](https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key/) |
| AAuth Supervision 1.0 | The PS–SS interface where a supervision server decides on the person's behalf | [openid/aauth-supervision](https://github.com/openid/aauth-supervision) | [html](https://openid.github.io/aauth-supervision/main.html) | not submitted to the IETF |
| AAuth Events 1.0 | Event delivery to agents through their agent provider | [openid/aauth-events](https://github.com/openid/aauth-events) | [html](https://openid.github.io/aauth-events/main.html) | [draft-hardt-aauth-events](https://datatracker.ietf.org/doc/draft-hardt-aauth-events/) |
| AAuth Rich Resource Requests (R3) 1.0 | Authorization in MCP, OpenAPI, gRPC, and GraphQL vocabularies | [openid/aauth-r3](https://github.com/openid/aauth-r3) | [html](https://openid.github.io/aauth-r3/main.html) | [draft-hardt-aauth-r3](https://datatracker.ietf.org/doc/draft-hardt-aauth-r3/) |
| AAuth Budgets 1.0 | Spending ceilings for metered resources | [openid/aauth-budgets](https://github.com/openid/aauth-budgets) | [html](https://openid.github.io/aauth-budgets/main.html) | [draft-hardt-aauth-budgets](https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets/) |

## Contributed, not adopted

| Draft | Scope | Discussion | Editor's Copy |
|---|---|---|---|
| [AAuth Bootstrap Guidance](https://datatracker.ietf.org/doc/draft-hardt-aauth-bootstrap/) | Informational: how an agent provider enrolls agents and issues agent tokens | [openid/aauth-bootstrap](https://github.com/openid/aauth-bootstrap) | [html](https://dickhardt.github.io/AAuth/draft-hardt-aauth-bootstrap.html) |

## Related material in dickhardt/AAuth

- [Updating from -11 to -12](https://github.com/dickhardt/AAuth/tree/main/upgrade-11-to-12)
- [Updating from -10 to -11](https://github.com/dickhardt/AAuth/tree/main/upgrade-10-to-11)
- [Interoperability Demo Profile](https://github.com/dickhardt/AAuth/blob/main/interop-demo-profile.md):
  the minimum live pieces needed to show interoperability

## Implementations

| Project | Kind |
|---|---|
| [packages-js](https://github.com/aauth-dev/packages-js) | TypeScript SDK for agents and MCP servers |
| [dotnet-samples](https://github.com/aauth-dev/dotnet-samples) | .NET SDK and samples |
| [aauth-python-library](https://github.com/christian-posta/aauth-python-library) | Python request signing and verification |
| [aauth-go-library](https://github.com/christian-posta/aauth-go-library) | Go request signing and verification |
| [regent-httpsig](https://github.com/regent-protocol/regent-httpsig) | Python resource-side verification and budgets metering |
| [keycloak-aauth-extension](https://github.com/christian-posta/keycloak-aauth-extension) | Keycloak SPI |
| [aauth-person-server](https://github.com/christian-posta/aauth-person-server) | Person server with missions |
| [extauth-aauth-resource](https://github.com/christian-posta/extauth-aauth-resource) | Envoy / agentgateway ext-authz that makes an HTTP, MCP, or A2A service an AAuth resource |
| [whoami](https://github.com/aauth-dev/whoami) | Identity claims resource |
| [proxy](https://github.com/aauth-dev/proxy) | The user's AAuth agent as an MCP server |
| [AAuth Web Agent](https://web-agent.aauth.dev) | Protocol playground |
| [AAuth Explorer](https://explorer.aauth.dev) | Walkthrough of the protocol flows |
| [aauth-full-demo](https://github.com/christian-posta/aauth-full-demo) | A2A multi-agent flow with Keycloak and user consent |
| [ThunderID](https://github.com/thiva-k/thunder/tree/feat/aauth-person-server/backend/internal/aauth) | Person server in the ThunderID IAM stack (Go): person and auth tokens, missions, sub-agents |
| [aauth-rust](https://gitlab.com/sidecat-dev/aauth-rust) | Rust library for every party: agent, agent provider, resource, person server, access server, and supervision server |
| [aauth-go](https://gitlab.com/sidecat-dev/aauth-go) | Go library for every party: agent, agent provider, resource, person server, access server, and supervision server |
| [aauth-conformance](https://gitlab.com/sidecat-dev/aauth-conformance) | Wire-level conformance suite for implementations and deployed servers, with the AAuth Budgets [implementation report](https://gitlab.com/sidecat-dev/aauth-conformance/-/blob/main/reports/budgets-implementation-report.md) and [test vectors](https://gitlab.com/sidecat-dev/aauth-conformance/-/blob/main/vectors/budgets/) for aauth-go and aauth-rust |
| [aauth.sidecat.dev](https://aauth.sidecat.dev) | Public AAuth servers for every party, in Rust and Go, and a conformance service that grades a deployment by URL |
| [aauth-supervision-server](https://github.com/xmuruaga/aauth-supervision-server) | Python supervision server for AAuth Supervision |
| [Regent Protocol](https://get4agent.com) | AAuth Budgets in production at get4agent.com (marketplace resource and provisioning server): allocations, refusals with `required`, the streaming cost-omitted mode, the usage endpoint, and sub-agent delegation |
| [tokenpony](https://tokenpony.dev) | Metered LLM inference implementing [TPX](https://tokenpony.dev/spec/); adding AAuth Budgets over the same metering core |

To add an implementation, open a pull request against this file.

## Community

- [aauth.dev](https://www.aauth.dev): explainers, diagrams, and the AAuth Explorer
- [AAuth community Slack](https://www.aauth.dev/slack): implementation discussion

## Related work

The charter lists these groups for coordination.

OpenID Foundation:

- [AB/Connect](https://openid.net/wg/connect/) (OpenID Connect, Enterprise Extensions, Federation)
- [AuthZEN](https://openid.net/wg/authzen/)
- [eKYC & IDA](https://openid.net/wg/ekyc-ida/), including the
  [OpenID Authority draft](https://github.com/openid/eKYC-IDA-Authority)
- [Digital Credentials Protocols (DCP)](https://openid.net/wg/digital-credentials-protocols/)
- [Digital Credentials Harmonized Presentation (DCHP)](https://openid.net/wg/digital-credentials-harmonized-presentation-working-group/)
- [IPSIE](https://openid.net/wg/ipsie/)
- [Shared Signals](https://openid.net/wg/sharedsignals/)
- [Artificial Intelligence Identity Management Community Group](https://openid.net/cg/artificial-intelligence-identity-management-community-group/)

IETF:

- [OAuth WG](https://datatracker.ietf.org/wg/oauth/about/)
- [HTTP WG (httpbis)](https://datatracker.ietf.org/wg/httpbis/about/)
- [WIMSE](https://datatracker.ietf.org/wg/wimse/about/)
- [Web Bot Auth (webbotauth)](https://datatracker.ietf.org/wg/webbotauth/about/)

Other:

- [FIDO Alliance](https://fidoalliance.org/)
- [W3C](https://www.w3.org/)
- Linux Foundation: [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
  and [Agent2Agent (A2A)](https://a2a-protocol.org/)

## OpenID Foundation policies

- [IPR Contribution Agreement](https://openid.net/intellectual-property/)
- [IPR Policy](https://openid.net/wp-content/uploads/2024/10/OIDF-Policy_IPR-Policy_Final_2024-10-19.pdf)
- [Process Document](https://openid.net/wp-content/uploads/2024/10/OIDF_Process-Document_Final_2024-10-19.pdf)
- [Antitrust Policy](https://openid.net/wp-content/uploads/2024/09/OIDF-Antitrust-Policy_Final_2024-09-12.pdf)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [All OpenID Foundation policies](https://openid.net/policies/)
