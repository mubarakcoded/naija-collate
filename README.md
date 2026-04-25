# NaijaCollate

Real-time, cryptographically verifiable election result collation — built on Nostr.

---

## Background

On 25 February 2023, INEC's IReV portal went down during Nigeria's presidential election. The system designed to let citizens watch results upload in real time failed at the exact moment it mattered. What followed was the usual: manual collation at higher levels, disputes, court cases, and a population left wondering what actually happened at polling units across 36 states and the FCT.

Party agents, domestic observers, and EU monitors all had physical copies of Form EC8A at 176,846 polling units. The problem was never the data — it was the lack of any tamper-proof, censorship-resistant way to get that data into the public record *before* it passed through centralised collation.

That is what this tool is for.

---

## What it does

- **Agents submit results** using a Nostr keypair (browser extension or generated in-page). Each submission is a cryptographically signed event that goes to multiple independent relays simultaneously.
- **Anyone can verify** — paste a polling unit code or event ID to retrieve the full result with a live signature check. No login, no API key, no trust required.
- **Discrepancy detection** — when two different agents submit conflicting numbers for the same polling unit, the dashboard flags it immediately. That is a red flag worth investigating, and it is visible to everyone.
- **Parallel collation** — totals are computed client-side from raw relay events. The aggregation happens in your browser. There is no backend doing anything to the numbers.
- **Export** — download everything as CSV for independent analysis.

---

## How the trust model works

Every result is published as a Nostr `kind:30078` event with a secp256k1 signature. The event ID is a SHA-256 hash of the content. Any deviation from the original — any edit, any substitution — produces a different hash and invalidates the signature.

```
agent fills form
     ↓
event serialised + hashed (SHA-256)
     ↓
signed with agent's secp256k1 private key
     ↓
broadcast to 4+ independent relays simultaneously
     ↓
anyone anywhere queries the relay, verifies signature, tallies
```

There is no server that owns the data. There is no company to pressure. The worst case is a relay going offline — the signed event still exists on other relays, and any relay can resync it.

---

## Event schema

```json
{
  "kind": 30078,
  "tags": [
    ["d",           "naija-2023-presidential-Lagos-Ikeja-Aguda-24/01/08/001"],
    ["t",           "naija-collation-2023-presidential"],
    ["state",       "Lagos"],
    ["lga",         "Ikeja"],
    ["ward",        "Aguda"],
    ["pu_code",     "24/01/08/001"],
    ["pu_name",     "Aguda Primary School I"],
    ["registered",  "647"],
    ["accredited",  "412"],
    ["valid",       "408"],
    ["rejected",    "4"],
    ["r", "APC",  "Bola Ahmed Tinubu",    "102"],
    ["r", "PDP",  "Atiku Abubakar",       "68"],
    ["r", "LP",   "Peter Obi",            "225"],
    ["r", "NNPP", "Rabiu Musa Kwankwaso", "13"],
    ["image",       "https://nostr.build/..."]
  ],
  "content": "Polling unit result — signed by accredited agent"
}
```

`kind:30078` is a parameterised replaceable event per NIP-78. The `d` tag uniquely identifies a polling unit per election. An agent can correct their own submission (same pubkey + d-tag → relay keeps only the latest), but a different agent submitting the same PU creates a separate event — enabling independent cross-checking and discrepancy detection.

The `#t` filter (`naija-collation-2023-presidential`) lets relays return only election-relevant events without a full table scan.

---

## Running it locally

It is a single HTML file with no build step and no server dependencies.

```bash
git clone https://github.com/mubarakcoded/naija-collate
cd naija-collate
open index.html        # macOS
xdg-open index.html    # Linux
# or just drag it into any browser
```

The only external dependency is `nostr-tools` loaded from `esm.sh`. Everything else — signature verification, relay connections, aggregation — runs in your browser.

---

## Relays

By default the app connects to:

- `wss://relay.damus.io`
- `wss://nos.lol`
- `wss://relay.nostr.band`
- `wss://nostr.wine`

You can fork and add relays closer to home, or self-host a relay (e.g. [strfry](https://github.com/hoytech/strfry)) specifically for election data so the results live on infrastructure you control.

---

## Key management

**Recommended:** Use a NIP-07 browser extension (Alby, nos2x, Amber on Android). Your private key never touches this page.

**Fallback:** Generate a key in-page. It is stored in `localStorage` and persists across sessions. Back it up somewhere offline — if you lose it, you lose the ability to update your submissions.

Your public key (`npub`) is your identity. Every result you submit is permanently attributed to it. Think of it as signing your name on the Form EC8A.

---

## Discrepancy detection

The dashboard shows a ⚠️ counter for polling units where multiple agents submitted different vote counts. This is the most important feature for election monitoring.

A discrepancy does not automatically mean fraud — it could be a data entry error. But it is a signal that the specific polling unit deserves a second look, and the flag is public from the moment it appears.

---

## What is missing (and what comes next)

- **Witness / co-sign**: Let other agents sign an attestation that they saw the same result sheet. More signers = more confidence.
- **BVAS serial number**: Embed the BVAS device ID in the event so results can be tied back to specific machines.
- **Offline support**: The form should work without internet and queue submissions for when connectivity returns — critical for agents at rural polling units.
- **Native mobile app**: A lightweight Android app using Amber for signing would reduce friction significantly.
- **INEC PU code validation**: Validate the format (`state/lga/ward/unit`) before submission to catch typos that cause missed lookups.

PRs welcome on all of the above.

---

## Contributing

The entire project is one HTML file. No framework, no build toolchain. Open an issue or send a PR. If you are running a Nostr relay and want to host a dedicated election relay, reach out.

---

## Licence

MIT. Take it, adapt it, run it anywhere you need it.
