# WORK IN PROGRESS
This document provides general information to exchanges that are considering listing Mugle.

# Table of contents
- [General info](#general-info)
  * [What is Mugle?](#what-is-mugle)
  * [Current status](#current-status)
    + [Mainnet release](#mainnet-release)
    + [Roadmap](#roadmap)
  * [Contact info](#contact-info)
  * [What is the legal entity?](#what-is-the-legal-entity)
  * [Who is the project founder?](#who-is-the-project-founder)
  * [How is the project funded?](#how-is-the-project-funded)
  * [What about](#what-about)
    + [ICO?](#ico)
    + [Airdrops?](#airdrops)
    + [Pre-mine?](#pre-mine)
    + [Founder's rewards?](#founder-s-rewards)
    + [Development company?](#development-company)
    + [CEO?](#ceo)
    + [Advisors?](#advisors)
  * [How many key contributors etc. What type of roles, show github links.](#how-many-key-contributors-etc-what-type-of-roles--show-github-links)
- [Technical](#technical)
  * [Protocol overview](#protocol-overview)
  * [Proof of Work](#proof-of-work)
  * [Block explorers](#block-explorers)
  * [Scheduled hard forks](#scheduled-hard-forks)
  * [Security audits](#security-audits)
  * [Practical integration details](#practical-integration-details)
    + [Recommended amount of confirmations](#recommended-amount-of-confirmations)
  * [API Documentation](#api-documentation)
- [Economics](#economics)
  * [Decimals supported](#decimals-supported)
  * [Emission rate](#emission-rate)
  * [Current supply](#current-supply)
  * [Total supply](#total-supply)
  * [Token distribution plan](#token-distribution-plan)
    + [Locked or partially locked tokens](#locked-or-partially-locked-tokens)
    + [Private sales](#private-sales)
    + [Token buybacks](#token-buybacks)
  * [Valuation](#valuation)
    + [Projected token price](#projected-token-price)
    + [Projected marketcap](#projected-marketcap)
    + [Planned efforts to make the value of the token increase](#planned-efforts-to-make-the-value-of-the-token-increase)
- [Governance](#governance)
  * [Token voting rights](#token-voting-rights)
- [Community](#community)
- [Exchange related integration](#exchange-related-integration)
  * [Listing details](#listing-details)
    + [Currency Code](#currency-code)
    + [Currency Symbol](#currency-symbol)
    + [Project Logo](#project-logo)
  * [About integrating Tor as a transaction method](#about-integrating-tor-as-a-transaction-method)
- [Exchange info](#exchange-info)
  * [Exchange supported transaction method](#exchange-supported-transaction-method)
  * [Exchange KYC info](#exchange-kyc-info)
  * [Exchange contact info](#exchange-contact-info)
- [Legal](#legal)
  * [License](#license)
  * [Legal disclaimer](#legal-disclaimer)
  * [Law firms engaged](#law-firms-engaged)
  * [Financial auditors engaged](#financial-auditors-engaged)

# General info

## What is Mugle?
https://github.com/mugleproject/mugle/blob/master/doc/intro.md

## Current status

### Mainnet release

Done.

### Roadmap

https://github.com/mugleproject/mugle/milestones

### Website

https://mugle.org

### Whitepaper

Original MimbleWimble whitepaper: https://download.wpsoftware.net/bitcoin/wizardry/mimblewimble.txt

Andrew Poelstra's MimbleWimble whitepaper: https://download.wpsoftware.net/bitcoin/wizardry/mimblewimble.pdf

### Github repos

https://github.com/mugleproject/mugle

https://github.com/mugleproject/mugle-miner

https://github.com/mugleproject/mugle-pm

and many more in the [mimblewimble](https://github.com/mugleproject) github org.

### Contact info

Keybase: https://keybase.io/team/muglecoin

Gitter: https://gitter.im/mugle_community/

Forum: https://forum.mugle.org/

Security Process: https://github.com/mugleproject/mugle/blob/master/SECURITY.md

## What is the legal entity?

There is [no foundation](https://github.com/mugleproject/docs/wiki/Regarding-Foundations) or any kind of legal entity running this project. Mugle is run by volunteers and is sustained by donations.

## Who is the project founder?

The one and only [Ignotus Peverell](https://harrypotter.fandom.com/wiki/Ignotus_Peverell).

## How is the project funded?

We rely solely on donations to keep working on the project. See https://mugle.org/funding

## What about 

### ICO?

No ICO.

### Airdrops?

No airdrop.

### Pre-mine?

No premine.

### Founder's rewards?

No founder's reward.

### Development company?

Mugle is mostly backed by individuals volunteering their time to the project. While companies are more than welcome to provide resources and participate in Mugle's development, no single company is meant to influence the decision making process which is based on meritocracy.

### CEO?

No CEO.

### Advisors?

## How many key contributors etc. What type of roles, show github links.

On the development side, key contributors to the core project can be found in the [Github contribution graph](https://github.com/mugleproject/mugle/graphs/contributors).


# Technical

## Protocol overview

### Basic Features: Transaction model: is it similar to UTXO in Bitcoin or Account in ETH?

UTXO-based model, similar to Bitcoin, with the caveat that there are [no addresses](https://github.com/mugleproject/mugle/blob/master/doc/mugle4bitcoiners.md#wait-what-no-address) supported at the protocol level.

### Block time? 

1 minute

### How is consensus achieved?

Similar to Bitcoin, we use PoW mining and Nakamoto consensus.

### Is it possible to generate orphan blocks?

Yes, no different to Bitcoin, inherent of PoW mining.

### Confirmation for a transaction?

Block time is 1 minute, the main mugle wallet waits for 10 block confirmations before it enables reusing a transaction output.

### Are failed txs included in block and the fee of tx be spent?
### Are smart contracts supported?

No smart contracts but we can still support [some logic](https://github.com/mugleproject/mugle/blob/master/doc/contracts.md) on top of simple transaction.

### Support for mutiple kinds of coins on one blockchain? (waves for example)

Not at the moment, but we may support [Confidential Assets](https://forum.mugle.org/t/confidential-assets/1217) in the future.

### How many transaction types?

Only one.

### Any bonus, interest offered? if any, pls offer a **detailed** document

No bonuses.

### How are tx fees calculated?

1. Calculate tx_weight first: `MAX(-1 * (num_inputs + 4 * (num_change_outputs + 1), 1)` 
    * (+1 covers a single output on the receiver's side)
2. Calculate fee: `tx_weight * 0.001 MUGLE`

### Do you need to register an account?

No accounts.

### What's the Block structure?

Block Header structure documented [here](https://github.com/mugleproject/docs/wiki/Block-Header)

### What's the transaction structure?

See [Mugle Transactions Explained, Step-by-Step](https://medium.com/@brandonarvanaghi/mugle-transactions-explained-step-by-step-fdceb905a853) and [What’s inside a Mugle Transaction File?](https://medium.com/@brandonarvanaghi/whats-inside-a-mugle-transaction-file-f062a0dcbf99).

### What's the Coinbase Maturity
### Is Multi-sig supported?

## Proof of Work

Dual PoW based on [Cuckoo Cycle](https://github.com/tromp/cuckoo). See [How to mine Mugle](https://github.com/mugleproject/docs/wiki/How-to-mine-Mugle) and [Mugle's Proof of Work](https://github.com/mugleproject/mugle/blob/master/doc/pow/pow.md).

## Block explorers

https://github.com/mugleproject/docs/wiki/Community-projects#explorers

## Scheduled hard forks

Every six months for the first two years.

## Security audits

The [crowdfunding campaign](https://mugle.org/sec_audit) for the security audit is finalized. A company has been found to carry out the audit and they are meant to start on it soon. More details to be added soon. At the same time, Jean-Philippe Aumasson volunteered to do an independent security audit (read his report [here](https://mugle.org/audits/jpa-audit-report.html)).

Security Process: https://github.com/mugleproject/mugle/blob/master/SECURITY.md

## Practical integration details

### Recommended amount of confirmations

## API Documentation
* Detailed documentation
  https://github.com/mugleproject/mugle/tree/master/doc/api
* Invocations and responses
* Protocol: RPC? HTTP?
* Demo for interacting using Node APIs
 


# Economics

## Decimals supported
9 decimals.

## Emission rate

1 mugle per second forever. Each block contains a 60 mugles reward and the block confirmation time is targetted at 1 minute per block.

## Current supply
Ownership and distribution

## Total supply

The total supply is unlimited. See our [Monetary Policy](https://github.com/mugleproject/docs/wiki/Monetary-Policy) on why.

## Token distribution plan

There is **no token distribution plan** beyond the coinbase reward to the miner that mines a valid block.

### Locked or partially locked tokens

### Private sales

### Token buybacks

## Valuation

### Projected token price
We have no projected token price.

### Projected marketcap 
We have no market cap projections.

### Planned efforts to make the value of the token increase
We have no plans to increase the value of the token. We do however make continuous updates to the Mugle protocol and the supporting tools and services, which in turn may affect demand.



# Governance
https://mugle.org/governance

## Token voting rights

# Community

[List of community projects](https://github.com/mugleproject/docs/wiki/Community-projects)


# Exchange related integration

1. How to set up a node
   1. Hardware requirements
   2. Steps to set up a mainnet (docker preferred)
2. How to build a transaction and signing it offline.
   1. Transaction structure
   2. Broadcasting a signed transaction
   3. Instructions for how to interact with wallet or node with the private keys stored separately.
3. Address
   1. How to generate large amount of addresses
   2. Validating an address
   3. Demonstrations
   4. Mapping such that: 256bit private key -> public key -> address

## Listing details

### Currency Code
| MUGLE |
| --- |

### Currency Symbol
| ツ |
| --- |

### Project Logo
| [png](https://github.com/mugleproject/site/blob/master/assets/images/mugle-logo.png) | [svg](https://github.com/mugleproject/site/tree/master/assets/images/mugle-logo-master/svg) |
| --- | --- |

## About integrating Tor as a transaction method

Wallet Guide: https://github.com/mugleproject/docs/wiki/wallet-user-guide#listening-via-tor

### What is the benefit of using Tor as wallet listeners?
Tor gives users addresses, which allow support of payment proofs. It is more private and user-friendly to configure than HTTP listeners.

### Will it run like a BitTorrent node to sync?
No. Tor is only used for the wallet-to-wallet interaction, not by the node.

### Will Tor open myself up to extra random traffic?
No. Extra ports will not be publicly opened.

### What is Tor doing in the background?
It sits idle in the background waiting to be used for depositing or withdrawing.

### What about Tor's reputation with the dark net?
A diverse group of people are involved in Tor, and it is funded and used by governments, universities, and other reputable organizations.

See "Who uses Tor?": https://2019.www.torproject.org/about/torusers.html

See the Tor Project's sponsors: https://www.torproject.org/about/sponsors/

# Exchange info

![Exchange Warning](https://place-hold.it/750x30/f03c15/ffffff?text=Note:%20None%20of%20the%20exchanges%20listed%20below%20are%20endorsed%20or%20vetted.%20Use%20them%20at%20your%20own%20risk!&bold&fontsize=12)

## Exchange supported transaction method
Some (not all) exchanges and their supported transaction method (not completed yet):

| Exchanges | [Tor](https://github.com/mugleproject/docs/wiki/Wallet-User-Guide#sending-via-tor) | [HTTP](https://github.com/mugleproject/docs/wiki/Wallet-User-Guide#sending-via-http) | [File](https://github.com/mugleproject/docs/wiki/Wallet-User-Guide#sending-via-file) |
| --- | :---: | :---: | :---: |
| Bittrex | | | ✓ |
| Gate.io | | ✓ | |
| Hotbit | | ✓ | |
| Kucoin | | ✓ | |
| MXC | | ✓ | |
| Poloniex | | ✓ | ✓<sup>1</sup> |
| Tradeogre | | | ✓ |

<details>
  <summary>
  <i>Legend Table</i>
  </summary>

  | | |
  | :---: | :--- |
  | ✓ | supported |
  | ✓<sup>1</sup> | only deposit supported |

</details>

## Exchange KYC info
Some (not all) exchanges and their "Know Your Customer" details (not completed yet):

| Exchanges | Non-KYC | Partial | KYC
| --- | :---: | :---: | :---: |
| Bittrex |  | ✓ |  |
| Gate.io |  |  |  |
| Hotbit |  | ✓ |  |
| Kucoin |  | ✓ |  |
| MXC |  |  |  |
| Poloniex |  | ✓ |  |
| Tradeogre | ✓ |  |  |

Note: "Partial" is defined as having no KYC under a certain withdrawal limit.

## Exchange contact info 
Some (not all) exchanges and their contact details:

| Exchanges | Email | Help Desk | Telegram | Twitter |
| --- | :---: | :---: | :---: | :---: |
| Bittrex | | [[Link]](https://bittrexglobal.zendesk.com/hc/en-us/requests/new) | | <ul><li>Global: [@BittrexExchange](https://twitter.com/BittrexExchange)</li><li>US: [@bittrexUS](https://twitter.com/bittrexUS)</li><li>Co-Founder:  [@richiela](https://twitter.com/richiela)</li><ul>
| Gate.io | support@mail.gate.io | | [gate.io](https://t.me/gate_io) | |
| Hotbit | | [[Link]](https://help.hotbit.io/hc/en-us/requests/new) | <ul><li>[Hotbit English](https://t.me/Hotbit_English)</li><li>[Hotbit Chinese](https://t.me/Hotbit_Chinese)</li></ul> | [@Hotbit_news](https://twitter.com/Hotbit_news) |
| Kucoin | | [[Link]](https://kucoin.zendesk.com/hc/en-us/requests/new) | [KuCoin Exchange](https://t.me/joinchat/FMqUpg1_vED9MSDJPPcFkg) | [@kucoincom](https://twitter.com/kucoincom) | 
| MXC | service@mxc.com | | <ul><li>[MXC English (Official)](https://t.me/MXCEnglish)</li><li>[MXC Community Channel](https://t.me/MXCofficialNews)</li></ul> | <ul><li>[@MXC_Exchange](https://twitter.com/MXC_Exchange)</li><li>Community: [@MXC_Fans](https://twitter.com/MXC_Fans)</li></ul> |
| Poloniex | | <ul><li>Global: [[Link]](https://support.poloniex.com/hc/en-us/requests/new)</li><li>US: [[Link]](https://support.poloniexus.circle.com/hc/en-us/requests/new)</li></ul> | <ul><li>[Poloniex Announcements](https://t.me/PoloniexAnnouncements)</li><li>[Poloniex English](https://t.me/PoloniexEnglish)</li></ul> | [@Poloniex](http://twitter.com/poloniex) |
| Tradeogre | | | | [@tradeogre](https://twitter.com/tradeogre) |

# Legal

## License

## Legal disclaimer

## Law firms engaged

## Financial auditors engaged
