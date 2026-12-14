# Resonance — private messenger with a built-in crypto wallet
<img width="1525" height="760" alt="Resonance — private messenger with a built-in crypto wallet" src="docs/images/Resonance-banner.png">

**Web app for encrypted chats, crypto payments and protected deals — all in one account that needs no email and no phone number.**

`React 18` · `Web` · `Status: public UI demo` · `License: Apache 2.0`

> [!NOTE]
> **Just want to use Resonance?** You don't need this repository. Open **[web.resonance.my](https://web.resonance.my/register)** and create an account.
> This repository is for developers who want to see how the interface is built.

> [!IMPORTANT]
> **This repository is a public UI snapshot.** Chats, contacts, balances and escrow deals in this build come from mock data. There is no live API and no real network connection — sending a message or a payment only changes what you see on screen. <!-- TODO: confirm this matches the demo build before publishing -->

---

## Contents

- [What Resonance is](#what-resonance-is)
- [How it fits into Neuronus](#how-it-fits-into-neuronus)
- [Your account is a seed](#your-account-is-a-seed)
- [Messaging](#messaging)
- [Wallet](#wallet)
- [Escrow](#escrow)
- [Spaces](#spaces)
- [Free and R+](#free-and-r)
- [You stay in control](#you-stay-in-control)
- [The app](#the-app)
- [This repository](#this-repository)
- [Getting started](#getting-started)
- [Related projects](#related-projects)

---

## What Resonance is

Resonance is a messenger and a wallet in one app. You can talk to someone, pay them, and make a protected deal with them without leaving the conversation.

Privacy is the default here, not a paid extra. Your account is not tied to your name, your email or your phone number.

## How it fits into Neuronus

Resonance is the **communication and payment layer** of the Neuronus ecosystem. Other Neuronus products connect to it.

```mermaid
flowchart LR
  subgraph Eco["Neuronus ecosystem"]
    N["NeuroNode<br/>operators earn"]
    B["Space Builder<br/>owners build Spaces"]
  end
  subgraph Res["Resonance"]
    M["Messenger"]
    W["Wallet"]
    E["Escrow"]
    S["Spaces"]
  end
  N -. "payouts" .-> W
  B --> S
  M --- W
  W --- E
  M --- S
```

- **[NeuroNode](https://github.com/Neuronus-Computing/neuronode-demo)** operators receive their earnings in a Resonance wallet.
- **[Space Builder](https://github.com/Neuronus-Computing/resonance-space-builder-demo)** creates Spaces — small bots that run inside Resonance channels.

## Your account is a seed

Most messengers ask who you are before you can write a single message. Resonance does not. When you sign up, the app creates a **16-word seed**. That seed is your account.

| | Classic messenger | Resonance |
|---|---|---|
| Email address | Usually required | Not needed |
| Phone number | Usually required | Not needed |
| Real name | Often required | Not needed |
| What proves it is you | Password and SMS code | Your 16-word seed |
| Getting back in on a new device | Email or SMS reset | Enter your seed |

<!-- TODO: confirm the sign-up fields with the dev team before publishing -->

```mermaid
sequenceDiagram
  autonumber
  participant Y as You
  participant R as Resonance
  Y->>R: Create an account
  R-->>Y: Your 16-word seed
  Note over Y: Write it down and keep it safe
  Y->>R: Sign in with the seed
  R-->>Y: Chats, wallet and escrow
```

Keep the seed safe. Anyone who has it has your account.

## Messaging

- **End-to-end encrypted chats.** Only you and the person you talk to can read the messages.
- **Contact requests.** Nobody can write to you until you accept their request. You can add a contact by scanning a QR code.
- **Groups and channels.** Channels can have a public link, so people can find and join them.
- **Calls.** Start a call from any conversation.
- **Paid attachments.** Send a file that opens only after the other person pays for it.

How a message travels:

```mermaid
flowchart LR
  Y["You"] --> V1["OpenVPN<br/>tunnel"] --> S1["2 servers"] --> T["Tor<br/>network"] --> S2["2 more<br/>servers"] --> V2["OpenVPN<br/>tunnel"] --> C["Stored<br/>encrypted"]
```

A message does not go straight from you to the server. It passes through several tunnels and servers, and each step hides a little more about where it came from.

<!-- TODO: confirm the route with the dev team before publishing — number of servers, order of the steps, and the rented-phone step described on resonance.my -->

## Wallet

The wallet is part of the app. You don't need a second service to pay someone you are already talking to.

```mermaid
flowchart LR
  I1["NeuroNode earnings"] --> W["Your Resonance wallet"]
  I2["Payments from contacts"] --> W
  I3["Cash to crypto"] --> W
  W --> O1["Pay inside a chat"]
  W --> O2["Fund an escrow deal"]
  W --> O3["Unlock a paid attachment"]
```

- **Coins:** NeuroCoin (NCNC), Bitcoin and more. <!-- TODO: full list of supported coins -->
- **Pay in chat.** Send a payment to a contact from the conversation.
- **Cash to crypto.** Top up your wallet with cash sent by post. <!-- TODO: confirm this service is live and which currencies it takes -->
- **History.** Every transaction is listed in one place.

## Escrow

Escrow lets two people who don't know each other make a deal safely. The money is locked until the work is done.

<img width="1525" height="760" alt="How escrow works in Resonance: lock, deliver, confirm, release" src="docs/images/Resonance-escrow.png">

```mermaid
sequenceDiagram
  autonumber
  participant B as Buyer
  participant E as Escrow
  participant S as Seller
  B->>E: Opens a deal and locks the payment
  Note over E: Neither side can touch the money
  S->>B: Delivers the work
  B->>E: Confirms delivery
  E->>S: Releases the payment
```

- **Paid in crypto.** No bank and no card company in the middle.
- **Locked means locked.** Neither the buyer nor the seller can take the money until the conditions are met.
- **Can be checked on-chain.** Both sides can see for themselves that the money is locked, and later that it was released.

If the two sides disagree, the deal goes to **Mr. Robot** — the AI judge of Resonance.

| What Mr. Robot looks at | |
|---|---|
| Contracts, proofs, media files and timestamps that both sides choose to submit | Yes |
| Your private chat | No |
| Who you are | No |

The decision is based on the evidence, not on identity.

## Spaces

A Space turns a Resonance channel into a small bot, a profile and a tiny website in one. Visitors type a command such as `/menu` or `/reserve`, and the Space answers with text, a map, a form or a payment request.

Anyone can join a Space. To make your own, use **[Resonance Space Builder](https://github.com/Neuronus-Computing/resonance-space-builder-demo)** — no code needed.

## Free and R+

| Plan | What you get |
|---|---|
| **Resonance** (free) | Messages, wallet, join any Space |
| **R+** (paid, monthly) | Everything in the free plan, plus: host your own Spaces, bot builder, zero-fee escrow, larger file transfers, profile customization |

Current prices are on the [Neuronus pricing page](https://neuronus.net/pricing).

## You stay in control

- **No personal data to start.** A seed, not an email or a phone number.
- **Your own keys.** Manage your PGP keys in the settings. Share your public key by QR code or by link.
- **Messages that delete themselves.** Turn on auto-destruct for sensitive conversations.
- **You choose what others see.** Profile visibility, last seen and read receipts can each be turned off.
- **You choose who can write to you.** New contacts need your approval.

## The app
Sketch of the main screen in this demo:

<img width="1525" height="760" alt="Resonance main screen: messages, wallet and escrow in one app" src="docs/images/Resonance-app.png">

How the demo is wired:

```mermaid
flowchart LR
  P["Pages<br/>src/pages"] --> C["Components<br/>src/components"]
  P --> S["Redux store<br/>src/store"]
  S --> G["Sagas<br/>src/store/*/saga.js"]
  G --> A["API helper<br/>src/util"]
  A --> M["Mock data"]
```

<!-- TODO: confirm the paths above and the mock data folder once the demo code is pushed -->

---

## This repository

**Included:** the web interface (sign-in, messages, wallet, escrow, tools and settings screens), state management, a stubbed service layer, and mock data that simulates an account.

**Not included:** the messaging network, encryption and key services, the wallet backend, the escrow engine and the AI judge.

## Getting started

Requirements:

- Node.js 16 <!-- TODO: confirm the Node.js version for the demo build -->
- npm

```bash
npm install
npm start
```

Then open `http://localhost:3000`.

Release build:

```bash
npm run build
# Output: build/
```

## Architecture

| Layer | Path | What it does |
|---|---|---|
| Pages | `src/pages/` | Authentication, dashboard, messages, finance (wallet, escrow, history), tools, settings |
| Components | `src/components/` | Layout, top bar, sidebar, shared UI |
| State | `src/store/` | Redux + Redux-Saga — auth, chat, contacts, wallet, escrow |
| Routes | `src/routes/` | Public and signed-in routes |
| Helpers | `src/util/` | API and socket helpers — stubbed in this demo |
| Languages | `src/locales/` | Interface translations |

<!-- TODO: add the "Mock data" row with its real path once the demo code is pushed -->

## Project structure

```text
resonance/
├── docs/images/     README images
├── public/          Static files
├── src/
│   ├── assets/      Images, fonts, styles
│   ├── components/  Layout and shared UI
│   ├── locales/     Translations
│   ├── pages/       App screens
│   ├── routes/      Route definitions
│   ├── store/       Redux state and sagas
│   └── util/        API and socket helpers
└── package.json
```

## Related projects

- **[Resonance Space Builder](https://github.com/Neuronus-Computing/resonance-space-builder-demo)** — build Spaces for your Resonance channel without code
- **[NeuroNode](https://github.com/Neuronus-Computing/neuronode-demo)** — share your connection and get paid into your Resonance wallet
- **[NeuroSPN](https://github.com/Neuronus-Computing/neurospn-demo)** — the private network of the Neuronus ecosystem
- **[Neuronus Computing](https://neuronus.net/)** — the full ecosystem

## Security

Found a security issue? Please report it privately through [neuronus.net/contact](https://neuronus.net/contact) instead of opening a public issue. <!-- TODO: replace with a dedicated security contact -->

## License

Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) for the full text.

Copyright © 2026 Neuronus Computing.

You may use, copy, change and share this code, including for commercial use, under the terms of the license.

**Names and logos are not included.** "Neuronus", "Resonance" and their logos are trademarks of Neuronus Computing. The license does not give permission to use them (section 6 of the license). If you publish a modified version, give it a different name and logo.
