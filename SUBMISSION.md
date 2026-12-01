# AgentGate — hackathon submission (ready to paste)

All fields filled 2 Dec 2026 from live on-chain state. Paste into the
Binance Agent ID Hackathon project submission form (official survey:
https://app.binance.com/uni-qr/user-survey/fb26d2bd25e04329b1ba77c7b3811d23 —
Binance account login required). Submissions close 9 Dec 2026 08:00 UTC.

## Project name

AgentGate

## One-paragraph description

AgentGate is an on-chain allowlist registry that makes free mints and
claims fair for Agent ID holders. Projects create allowlist campaigns
with a slot limit and a deadline; only wallets holding an Agent ID can
register, one slot each. Because every user can hold exactly one
non-transferable Agent ID, the allowlist is sybil-resistant by
construction — no forms, no spreadsheets, no wallet spam. Projects
export their registrant list straight from the chain.

## Agent ID usage description

AgentGate integrates Agent ID at the smart-contract level, not just in
the UI. The `AgentGate` contract holds an immutable reference to the
official SPACE ID Agent ID registry
(`0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`, ERC-721) and its
`register()` function requires `balanceOf(msg.sender) > 0` — the
on-chain check Binance documents for Agent ID ownership. A registration
is one slot per address per campaign, and since an Agent ID is
non-transferable and limited to one per user, one slot per address
means one slot per real Agent ID holder. The frontend also reads the
registry to tell the connected wallet whether it holds an Agent ID
before it attempts to register. Agent ID is used purely as an
access-control gate; the contract never looks up or exposes other
people's wallets.

## Contract addresses

- AgentGate (BNB Chain mainnet): **0xd15c252F3C9dE3B6688dBBe7103b4858eBAa32b8** (deployed 18 Nov 2026; confirmed in `frontend/config.js` + broadcast logs, commit 3425ce2)
- Agent ID registry (read by the contract): `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`
- Source verified: **Sourcify exact match** (creation + runtime, verified
  18 Nov 2026) — BscScan displays the verified source:
  https://bscscan.com/address/0xd15c252F3C9dE3B6688dBBe7103b4858eBAa32b8#code

## Demo

- Video (41s walkthrough): https://github.com/Barkie303/agentgate/blob/master/demo/agentgate-demo.mp4
- Screenshots: `demo/screenshot-home.png`, `demo/screenshot-campaign.png`,
  `demo/screenshot-mobile.png` in this repo

## Website

**https://barkie303.github.io/agentgate/** (live, verified 19 Nov 2026)

## Repository

**https://github.com/Barkie303/agentgate** (public, verified 19 Nov 2026)

## Reward receiving address

**0x5278cA54Dee577519Cefd18bc6174cFeD4bcad37** (BNB Chain — the Agentic
Wallet holding Agent ID `barkie303.ai`; also the Genesis campaign creator)

## Traction (on-chain, as of 2 Dec 2026)

- 1 live campaign: "AgentGate Genesis" (100 slots, registration deadline
  9 Dec 2026 08:00 UTC), created 18 Nov 2026.
- 1 registered Agent ID address so far; registrations stay open until the
  deadline and every registration is a real Agent ID holder by contract
  rule (`balanceOf > 0` on the Agent ID registry).
- The contract has no admin role and never custodies funds; 14 Foundry
  tests pass.

## Award track

- **Agent ID Ecosystem Pioneer Award** — ranked on real Agent ID
  interactions with the submitted contract during the Submission Period.
- **Agent Application Innovation Award** — requires ≥30 interacting Agent
  ID addresses by 9 Dec 2026 08:00 UTC; the Genesis campaign is open for
  registrations until then.

## Checklist before submitting

- [x] Deploy AgentGate to BSC mainnet (needs BNB for gas + deployer approval) — done 18 Nov 21:57 WIB, 0xd15c252F3C9dE3B6688dBBe7103b4858eBAa32b8
- [x] Verify source — Sourcify exact match (creation + runtime) 18 Nov 2026; BscScan shows the verified source
- [x] Set `contractAddress` in `frontend/config.js`
- [x] Host the frontend, confirm campaigns load + register works on mainnet
- [x] Push repo to GitHub (public)
- [x] Fill in all submission fields (this file, 2 Dec 2026)
- [x] Record demo video + screenshots (`demo/`)
- [ ] Submit the form (official survey, needs Binance account login) —
      deadline 9 Dec 2026 08:00 UTC
- [ ] Drive Agent ID holders to register in the Genesis campaign
      (30+ interacting Agent ID addresses required for the Innovation
      Award; every registration also lifts the Pioneer ranking)
