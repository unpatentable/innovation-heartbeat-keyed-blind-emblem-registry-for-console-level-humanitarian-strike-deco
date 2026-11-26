# Heartbeat-Keyed Blind Emblem Registry for Console-Level Humanitarian Strike Deconfliction

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Conflict Resolution](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=conflict-resolution)

---

### Why We Invented This Technology
Aid workers and the civilians who depend on them are the people harmed: the Aid Worker Security Database records 350 aid workers killed in 2025 (387 in 2024), about one a day, with 907 killed, wounded or kidnapped in total and more than 1,010 deaths over 2023-2025. Gaza accounted for 186 of the 2025 deaths, 68% of them from air strikes, which is where notification of protected sites and convoys to armed forces should help most. The search did not confirm how humanitarian notification systems currently work or fail; my understanding is that coordinates still travel by email, spreadsheet and phone, with no provable receipt and no live link to targeting or drone operators. If nothing changes, roughly 350 responders a year keep dying and each strike triggers aid suspensions that cut off food and medical care for tens to hundreds of thousands of people. Authenticated low-power beacons, cryptographic receipts and tamper-evident shared logs now make a verifiable notification layer feasible, and cheap armed drones make it more urgent.

### The Innovation
## Abstract
Humanitarian notification today pushes plaintext coordinates to a liaison office and hopes for a voluntary reply. This concept inverts that. Protected footprints are published as a broadcast registry of keyed space-time tags that nobody can read. A tamper-resistant module at each strike or drone console tests only coordinates the operator already holds. The module receives its next decryption key only if its signed, constant-rate heartbeats reached a neutral custodian quorum, so acknowledgment is a by-product of capability. Each query is sealed in an escrowed ciphertext that custodians can later test against one struck cell only. Loss of convoy contact widens the protected envelope instead of expiring it.

## Background & Prior Work
OCHA-style humanitarian notification systems (HNS4D) send coordinates by email or spreadsheet to military liaison cells. The US Naval War College review notes that an acknowledgment does not show the information entered the targeting process. CNA (2022) describes an MIT Lincoln Laboratory-led prototype with a blockchain audit trail and optional receipt confirmation. The Whiteflag Protocol carries protective signs on blockchains and defines an "Acknowledge" reference code. ADEM, the ICRC/ETH digital emblem, marks network assets and deliberately lets verifiers inspect covertly. Generic private set membership protocols exist (Vos et al., PoPETs 2024; US 11909861).

All of these either disclose locations to an organisational recipient and rely on voluntary acknowledgment, or are general cryptography with no deconfliction use. None found ties acknowledgment to console-level capability, withholds locations until the querier already holds the coordinate, or gives auditors a single-cell equality test.

## Competitive Landscape & Strategic Edge
The players are UN OCHA and its deconfliction cells, the ICRC/ETH emblem work (now in the IETF DIEM effort), Whiteflag, defence-lab prototypes and commercial fleet trackers. Their shared blind spot is treating notification as message delivery to an institution. Documented failures such as the Taiz clinic strike cited by CNA occurred after coordinates were shared, which points to internal propagation as the break. A second blind spot is treating acknowledgment as a courtesy, when acknowledging creates liability. This design makes the receipt the price of the next key. It measures propagation across the party's consoles without learning its topology. It discloses less than today's plaintext lists, which gives both militaries and aid agencies a reason to prefer it.

## Core Concept
**Architecture and inversion.** There are four roles:
- Notifiers: credentialed aid organisations.
- A custodian quorum: t-of-n neutral bodies, for example 3-of-5.
- Parties to the conflict.
- Emblem Oracle Modules (EOMs): commodity FIPS 140-3 Level 3 secure elements or USB HSMs with open, reproducibly built firmware, one per strike-cell or ground-control console.

Three assumptions are reversed: push becomes pull, restricted distribution becomes public but unintelligible broadcast, and expiry on silence becomes widening on silence.

**Blind registry.** Space is quantised into 100 m MGRS cells c. Time is quantised into 15-minute slots s, grouped into 6-hour epochs e. For each party P and epoch, custodians run a distributed key generation for a scalar k(P,e) over ristretto255. A notifier computes x = P‖c‖s, or P‖c‖e for static sites, and blinds a hash-to-group of x. It obtains t partial evaluations of a threshold oblivious PRF (2HashDH, RFC 9497 style) with DLEQ proofs. The tag is:

τ = Trunc64(SHA-256(x ‖ H2G(x)^k))

Custodians never see coordinates. They see only a per-credential tag count, capped by a footprint quota to deter over-claiming, and a threshold-encrypted escrow copy opened only on dispute. Tags plus random decoys, padded to power-of-two buckets, are appended to a Merkle transparency log (RFC 6962 pattern). Each root R_v is threshold-signed. With N ≤ 10^7 tags, the per-lookup false-positive probability is N/2^64, about 5×10^-13.

**Reachability tubes on a time-expanded road graph.** A convoy declares a path of length L on the road graph, a departure time and a speed cap v_max, for example 40 km/h. For slot s, the tagged set is every cell within lateral buffer b (100–200 m) of the path interval [d_fix, min(L, d_fix + v_max·(t_end(s) − t_fix))]. Here d_fix and t_fix are the last authenticated position fix, initially the origin and departure.

- The full envelope is published before departure. By arithmetic, at 30 tags per route-km a 60 km, 4-hour movement needs at most about 29,000 tags, roughly 230 kB.
- Each in-transit fix is at most 340 bytes over Iridium SBD, LoRa or HF, and prunes future slots.
- If jamming or blackout stops fixes, nothing is pruned. The envelope keeps growing to the whole remaining route and persists for a grace period G, for example 2 hours past the window.

Silence therefore enlarges protection.

**Dissemination and local query.** Deltas are RaptorQ-encoded (RFC 6330) and sent over at least three independent one-way bearers, such as satellite broadcast, HF and internet mirrors. They enter a party's classified network through its existing data diode. Any K-plus-a-few symbols reconstruct a delta. Consoles re-serve deltas to peers by anti-entropy gossip.

The console software passes the EOM a target coordinate and a radius class (3×3, 5×5 or 7×7 cells). The EOM computes H2G(x)^k for each cell, for the current slot and epoch, and returns one bit: PROTECTED or NO RECORD. This drives an advisory overlay. That is 9–49 scalar multiplications, an estimated 1–3 s on smartcard-class hardware. The EOM refuses slots beyond the current and next one. A token bucket caps real queries, by default 240 per day.

**Heartbeat-keyed acknowledgment.** Every 60 s each EOM emits one fixed-length record of about 192 bytes: pseudonym, counter, truncated R_v of the loaded registry, a sealed query field, and a deterministic Ed25519 signature. Records are identical in size and cadence whether a query occurred or not, so they leak no operational tempo. Their fixed format suits automated cross-domain release.

Custodians wrap the next epoch's key shares to an EOM's public key only if at least φ (for example 80%) of its expected heartbeats arrived: no acknowledgment, no key. Notifiers receive a threshold-signed coverage receipt stating that the tag set is included under R_v and that m of M issued modules attested R_v within age Δ.

The network-science layer treats the party's unknown internal dissemination graph as a percolation process, observed only through per-module version lag:
- Coverage C_v(t) is the fraction of modules at version v or later.
- A fitted susceptible-infected spreading rate gives the time to 90% coverage.
- A persistent lagging cluster indicates a cut set, for example a liaison bottleneck. It is reported by pseudonym without revealing topology.
- A movement is flagged "effective" when C_v ≥ θ (default 0.9) with heartbeat age ≤ 10 min.

**Sealed query records and single-cell audit.** The sealed field is an ElGamal ciphertext (A, B) = (g^r, M·Y^r) under the custodians' threshold key Y. M is H2G(centre cell‖slot‖radius‖answer) for a real query, or a random point for a dummy. After an incident at an independently established cell c* and time, custodians run a plaintext equality test (Jakobsson–Juels) against candidate M* values near c*. They jointly compute (B/M*)^z and A^(z·y) with distributed blinding z, and the two are equal if and only if M = M*. The outcome is either "module j queried this cell at time t and was shown PROTECTED", or proof that no query preceded the strike. All other records stay sealed, which protects the party's unrelated operations.

**Alternative embodiments.**
- Parties without modules query the threshold oblivious PRF online from a phone. Custodians rate-limit by credential and log the blinded transcripts.
- Optionally, heartbeats carry a parent-pointer hash to reconstruct the dissemination tree. This improves bottleneck diagnosis but exposes command-structure shape, so it requires party consent.

## Physics & Logical Feasibility
Every component is existing technology: ristretto255 oblivious PRFs, threshold ElGamal, RaptorQ, Merkle logs, secure elements, data diodes, Iridium SBD and HF. Data volumes fit narrowband links. A static site with 25 cells and 4 epochs needs 100 tags, about 0.8 kB per day. A fix is one short-burst message. A heartbeat stream is 192 bytes per minute, about 26 bit/s per module.

Low-entropy coordinates are brute-forceable in principle, so secrecy rests on the key living only in tamper-resistant hardware or in the custodian quorum. It does not rest on hashing. Rate limits bound enumeration but do not eliminate it. Gaza, at about 365 km², has roughly 3.5 million cell-slots per day. A module's 240 queries at 25 cells cover 6,000 of them, about 0.2%.

The system assumes independent incident geolocation, an honest threshold of custodians, and the party's console software passing true coordinates. A false coordinate only yields a wrong answer for the party itself.

## Implementation Readiness & Key Constraints
- **Months 0–6:** open specification, reference cryptographic library, and a formal protocol model in a tool such as Tamarin.
- **Months 6–12:** EOM applet on a commodity HSM, custodian nodes, broadcast encoder, and a notifier app with the road-graph tube generator.
- **Months 12–18:** red-team testing and a tabletop exercise with a cooperating military and UN deconfliction staff.
- **Months 18–24:** a pilot in a permissive theatre, such as a peacekeeping mission.

The estimated budget is $18–30 million, under the ceiling. Dependencies are custodian governance agreements, party willingness to host modules and release heartbeats through guards, firmware certification, and GNSS-denied position fixes. Odometry and waypoint check-ins suffice, because tubes tolerate coarse fixes.

## Utility & Purpose
The system gives aid organisations cryptographic evidence, in close to real time, of how many strike consoles hold the registry version containing their notification. It also warns them when that channel has gone dark, before a convoy departs. It gives operators a machine-readable protected-status answer at the moment of targeting. It gives investigators proof that knowledge existed, or that no check was made, which bears on the feasible-precautions duty in Additional Protocol I, Article 57. Beneficiaries are aid workers, medical facilities, civilians dependent on convoys, and militaries seeking defensible evidence of due diligence. Immediate uses are convoy movements, temporary distribution points and medical evacuation routes.

## Potential Applications & Impact
The same blind-registry and heartbeat-keying pattern extends to:
- Cultural-property protection (Blue Shield lists).
- Peacekeeper and journalist movements.
- Demining teams.
- Civilian drone corridors in disaster airspace.
- Law-enforcement event deconfliction, where agencies must detect overlap without disclosing operations.

For research, it supplies the first measurable quantity for notification effectiveness, namely console coverage and time to coverage. That lets conflict-studies and network-science researchers evaluate deconfliction empirically. For law, sealed single-cell audits create an evidentiary standard that does not require a party to open its full targeting history, which could lower resistance to independent investigations. Over time, a public, party-neutral emblem registry could become the physical-world counterpart to the digital emblem under discussion at the IETF.

## Market/Adoption Feasibility (If Applicable)
Marginal costs are low. Modules are commodity tokens, estimated at $50–700 each. Custodian nodes are small server clusters. Broadcast capacity is leased. Adoption is driven by donors and UN agencies requiring verifiable notification, and by militaries wanting due-diligence evidence that reveals less than plaintext sharing. Barriers are political: hosting foreign-specified hardware near targeting systems, and agreeing custodians. Open publication, reproducible firmware, party-run acceptance testing and the advisory-only role (no weapon interlock) reduce these. A smartphone online mode lowers entry cost for non-state armed groups engaged through existing humanitarian dialogue.

## Risk & Counterarguments
- **Refusal.** A party may refuse modules or stop heartbeats. The system then proves non-coverage in real time but cannot compel protection.
- **Deliberate attacks.** These are not prevented, only evidenced.
- **Module compromise.** Physical extraction exposes that party's current-epoch tags to brute force. Short epochs and key withholding limit the damage.
- **Covert channels.** Parties may fear leakage through module output. Deterministic signatures, auditable randomness derivation and fixed formats mitigate this without fully eliminating it.
- **Over-claiming.** Blind tags hinder pre-vetting of claimed sites. Quotas and dispute escrow address abuse imperfectly.
- **False reassurance.** NO RECORD must never read as "lawful target".
- **Custodian collusion.** A colluding threshold breaks query secrecy.

## Open Questions & Future Research Directions
- What φ, θ and query budgets balance enumeration resistance against legitimate targeting tempo?
- Can anonymous credentials replace pseudonyms without weakening key gating?
- How should tubes handle off-road movement and aircraft?
- Would post-quantum oblivious PRFs and threshold encryption fit secure-element constraints?
- What evidentiary weight would courts give sealed-record equality tests, and what custody rules are needed?
- How well does version-lag inference detect bottlenecks under adversarial delay?
- Which governance models suit custodian selection, including regional bodies?
- Do advisory overlays measurably change operator decisions? This needs human-factors study.

## Novelty Threshold Justification
**Medium Novelty.** Every primitive is known. The synthesis is not found in the closest prior art: the [Whiteflag Protocol](https://standard.whiteflagprotocol.org/v1/) (on-chain signs with a voluntary acknowledge code), [ADEM](https://www.ietf.org/archive/id/draft-linker-diem-adem-core-00.html) (network-asset emblem with covert inspection and no acknowledgment), and the Lincoln Laboratory prototype described by [CNA](https://www.cna.org/reports/2022/03/Improving-Protection-of-Humanitarian-Organizations-in-Armed-Conflict.pdf) (blockchain audit trail with requested receipts). Four elements are new:
- Acknowledgment enforced by heartbeat-gated epoch keying at console granularity.
- Protected status disclosed only to a querier already holding the coordinate.
- Escrowed query records opened by single-cell equality test.
- Reachability tubes that widen on silence.

Three searches found no publication combining these. That is not proof of absence.

## References & Prior Art Checks
From recall, without URLs:
- RFC 9497 (OPRFs), RFC 6330 (RaptorQ), RFC 6962 (Certificate Transparency).
- Jakobsson & Juels, "Mix and Match" (2000).
- Narayanan et al., "Location Privacy via Private Proximity Testing" (NDSS 2011).
- Zhou & Gollmann, fair non-repudiation (1996).
- Additional Protocol I, Annex I and Article 57.

**Prior art searched:**
1. "privacy-preserving humanitarian deconfliction notification cryptographic private set membership no-strike list protected sites query"
   - [Vos et al., PoPETs 2024](https://petsymposium.org/popets/2024/popets-2024-0074.pdf)
   - [US 11909861](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11909861)
   - [Just Security](https://www.justsecurity.org/97384/humanitarian-notification-gaza/)
   - [US Naval War College HNS4D paper](https://usnwc.edu/_images/portals/14/Documents/Reviewing-Guidance-and-Perspectives-on-Humanitarian-Notification-Systems-for-Deconfliction--Oct-20223210.pdf)
   - [CNA 2022](https://www.cna.org/reports/2022/03/Improving-Protection-of-Humanitarian-Organizations-in-Armed-Conflict.pdf)
2. "Whiteflag protocol OR "digital emblem" ADEM humanitarian convoy protective sign cryptographic acknowledgement of receipt warring party"
   - [Whiteflag specification](https://standard.whiteflagprotocol.org/v1/)
   - [ADEM core draft](https://www.ietf.org/archive/id/draft-linker-diem-adem-core-00.html)
   - [ICRC digital emblem report](https://www.icrc.org/sites/default/files/topic/file_plus_list/icrc_digitalizing_the_rcrc_emblem.pdf)
   - [ETH news](https://ethz.ch/en/news-and-events/eth-news/news/2023/11/digital-emblem-for-humanitarian-law-in-cyberspace.html)
3. "humanitarian notification system deconfliction proof of receipt acknowledgment drone operators secure hardware token oblivious PRF geofence audit log"
   - [NRC explainer](https://www.nrc.no/globalassets/pdf/reports/protection-of-civilians-and-access/nrc-notifications-explainer.pdf)
   - [ZAPS](https://arxiv.org/html/2508.17043v1)
   - The Naval War College and CNA documents above.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/heartbeat-keyed-blind-emblem-registry-for-console-level-humanitarian-strike-deconfliction)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-heartbeat-keyed-blind-emblem-registry-for-console-level-humanitarian-strike-deconfliction)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-heartbeat-keyed-blind-emblem-registry-for-console-level-humanitarian-strike-deconfliction)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Heartbeat-Keyed-Blind-Emblem-Registry-for-Console-Level-Humanitarian-Strike-Deconfliction.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Heartbeat-Keyed-Blind-Emblem-Registry-for-Console-Level-Humanitarian-S.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Heartbeat-Keyed-Blind-Emblem-Registry-for-Console-Level-Humanitarian.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/0qO5XbCQ04wVzupBxJNcel2lzuY0JiImWmkfNUxExso)
- [View Implementation Guide on Arweave](https://arweave.net/CJxX3TeeDLxT0ZZ3jytS1gwfkT56jqJz8T1PWqfqssw)

**Suggested Citation:**
> Unpatentable.org (2026). *Heartbeat-Keyed Blind Emblem Registry for Console-Level Humanitarian Strike Deconfliction.* Defensive Publication Series.
> https://unpatentable.org/innovation/heartbeat-keyed-blind-emblem-registry-for-console-level-humanitarian-strike-deconfliction

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Conflict Resolution",
  "published": "2026-11-26",
  "arweave_main_tx": "0qO5XbCQ04wVzupBxJNcel2lzuY0JiImWmkfNUxExso",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "CJxX3TeeDLxT0ZZ3jytS1gwfkT56jqJz8T1PWqfqssw",
  "value_unlocked": "$118B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
