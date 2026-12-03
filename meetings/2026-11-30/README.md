# AAuth WG Meeting: 2026-11-30

Monday, November 30, 2026, 10:00–11:00 PST (13:00 EST · 18:00 UTC · 19:00 CET),
by Zoom. Joining details are in the
[calendar event](https://openid.github.io/aauth/).

Meeting Chair: Dick Hardt

## Agenda

1. Note Really Well
2. Meeting Context
3. Introductions
4. AAuth So Far
5. AAuth Overview
6. Contributor Poll
7. OpenID Standardization Process
8. Decisions
   - Editors and Chairs
   - WG Scope
   - Adopt WG Drafts
   - AI-assisted Contributions
9. Related Work
10. Proposed Next Steps
11. AOB

## Materials

- [Slides](slides.pdf), Dick Hardt

Drafts proposed for adoption:

- OpenID Signature Keys: [draft-hardt-httpbis-signature-key](https://datatracker.ietf.org/doc/draft-hardt-httpbis-signature-key/)
- AAuth Protocol: [draft-hardt-oauth-aauth-protocol](https://datatracker.ietf.org/doc/draft-hardt-oauth-aauth-protocol/)
- AAuth Budgets: [draft-hardt-aauth-budgets](https://datatracker.ietf.org/doc/draft-hardt-aauth-budgets/)
- AAuth Rich Resource Requests (R3): [draft-hardt-aauth-r3](https://datatracker.ietf.org/doc/draft-hardt-aauth-r3/)
- AAuth Events: [draft-hardt-aauth-events](https://datatracker.ietf.org/doc/draft-hardt-aauth-events/)
- AAuth Supervision: [draft-hardt-aauth-supervision](https://dickhardt.github.io/AAuth/draft-hardt-aauth-supervision.html)

## Minutes

### Attendees
- Dick Hardt (Hellō)
- Karl McGuinness
- Zach Gruenberg
- Idowu Samuel Bioku (assentry.io)
- Amit Ronen (NewCore, R&D)
- Ronny Orot (NewCore)
- Aarik Gulaya
- Jonathan Enudeme
- Xabier Muruaga
- Kristopher Clark
- Rakesh Gohel
- David Van Bruwaene
- Ratan Sharma (palo alto)
- Andrii Deinega
- Gary McCoy, CEO WEIR AI (weir.ai)
- Dominik Zachar (FeirAI)
- John Kemp (Independent)
- Matthew Rucker
- Alex Babeanu (Indykite)
- Fábio Laranjeira (Biometrid)
- Robert Gallagher (Mastercard)
- Rocio Aramberri (Zapier)
- Franco Cassar Manghi
- Silver Nsaka (Iondra)
- Lance Ennen
- Fareed Kadiri (Realworld)
- Rouven Heck
- Govindaraj Palanisamy 
- Hiram Gonzalez (Rula) 
- Dmitry Izumskiy (ServiceNow)
- Victor Lu (Independent)
- Michael Krotscheck (Zillow)
- Geoffrey Sanders (Socure)
- Osman Elsayed (Visma e-conomic)
- Thilina Senarath (Choreo Labs)
- Amihai Neiderman (Newcore)
- Alex Potter
- Denis Gerić
- Souvik Banerjee (Amla Labs)
- Christian Eloysio
- Kamil Potrec (Keycard)
- Eric LELEU (Gravitee)
- Adrian Field (OneID)
- Joshua Gay (sidecat.ai)
- Heather Flanagan (Spherical Cow Consulting)
- Mike Kiser (SailPoint)
- Kellen Carl
- Wayne Chang (SpruceID)
- Rish Mehta
- Abay Aubakirov (Regent Protocol)
- Peter Marirosans (Concordium)
- Peter Rosemann (Alpin Insight Solutions)
- Hodari McCLain (OIDF)
- Mike Leszcz - OIDF
- Alistair Thornton
- Austin Lowther
- Sanjay Dalal (channelseal)
- Ben Curtis
- John Wang
- Tom VAUTRIN
- Akram Sheriff
- Tom Jones
- Sofia Desenberg (JPMC)
- John Kemp
- Atul Goyal (MongoDB)
- Francesco Marnoni Moretto
- Sayat Kakzhanov (REGENT)
- Bhavna Bhatnagar
- King Yew Choo
- Senilka Madurapperumage (Choreo Labs)
- Andrian Gropa
- David Cowden
- David Croston
- Debayan Basu
- Debbie Bucci
- Flemming Andreasen
- Francesco Marinoni Moretto
- Igor Yarkov
- Joseph Holsten
- Niki Aimable Niyikiza
- Omar Z
- Ranga Vinjamuri
- Sharath Rajasekar
- Stephen Smith
- Sunil Soprey
- Uday Hari
- Yu Kikuchi
- Lukasz Jaromin
- Dima Postnikov
- Zach Gruenberg
- Joseph Holsten
- Rocio Aramberri
- Matt Rucker
- Gail Hodges
- Rohit Khare
- Ken Huang
- Anthony Pankin
- Elena Yunusov
- Victor Sizaret (Starkware)

### Discussion

#### Presentations

The AAuth background, architecture, working-group process, proposed scope, and related work were presented in the slide deck. These minutes record the questions and comments rather than repeating the deck.

#### Participation and meeting time

Mike Leszcz clarified that attendees need a signed contribution agreement to contribute, but may observe without one. He suggested considering an alternate call time. King Yew Choo noted conflicts with Thursday meetings, and difficulty with the current time for Japan and Australia was raised in the chat. No change to the Monday time was agreed.

#### Bringing work to the group

Alex Babeanu asked how to propose a new draft. Dick suggested discussing an idea with the working group before preparing a full draft. Bioku Samuel asked about sharing a related implementation; Dick invited him to post to the list about a future presentation.

#### Chair and editor roles

Heather Flanagan raised the workload and potential conflict of having the same person chair and edit. Zach Gruenberg offered to help as a co-chair or editor. King asked about the selection process. Wayne Chang supported waiting to see how the group works together, and suggested setting a target date and recusal where an editorial conflict arises. Gail Hodges suggested that the community develop co-chair criteria; Dick proposed doing that asynchronously.

#### Scope and coordination

Łukasz Jaromin asked how broadly the scope covers AAuth-related proposals. Govindaraj Palanisamy asked about Shared Signals coordination; Mike Kiser offered to help bridge the groups. Adrian Field asked how AAuth relates to other agentic protocols. David Van Bruwaene raised whether records of agent actions fall within scope. Ben asked how the exclusion of person-server or supervisor decision-making fits with authorization being in scope; Dick clarified that UX and screen design are out of scope. Christian Posta asked whether agent identity bootstrap is in scope; Dick confirmed it is, while leaving open whether the guidance needs standardization.

#### Other questions and comments

Victor Lu raised terminology for *agent identity*, *agent credential*, and *agent identifier*. Govindaraj raised agent registration, discovery, capabilities, and agent-to-agent communication. Jonathan Enudeme asked how individuals and organizations would see what their agents had done. Silver Nsaka asked how an organizational agent owner would be represented. These were left for further discussion.

### Decisions

- Dick will serve as initial chair and editor. Selection of additional co-chairs was deferred.
- The proposed WG scope was adopted.
- All the proposed drafts were adopted.
- The updated CONTRIBUTIONS.md section relating to AI assistent content was adopted. Gail noted that working-group practices must not conflict with Foundation-wide policies.

### Action items

- [ ] Dick: incorporate open issues from current repos, adapt the adopted drafts to OIDF conventions, including registry references, and prepare the working-group repositories.
- [ ] Dick: review the meeting notes and post them to the list and repository.
- [ ] Working group: discuss agent identity bootstrap at the next call, including whether an informational document is sufficient.
- [ ] Working group: develop co-chair selection criteria asynchronously.
- [ ] Victor Lu: bring the agent terminology proposal to the mailing list.
- [ ] Bioku Samuel: post to the list about presenting his related implementation.
