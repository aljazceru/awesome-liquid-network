---
title: "Liquid Network"
description: "The Liquid Network is a Bitcoin sidechain for fast, confidential settlement and issued assets. One-minute blocks; two confirmations settle a transfer."
permalink: /
---

# Liquid Network

## What is the Liquid Network?

The Liquid Network is an open-source Bitcoin sidechain for fast, confidential settlement and issued assets. It uses a federated consensus model called Strong Federations: functionaries take turns proposing a block every minute, and a threshold of blocksigners must sign each block. A transfer is final after two confirmations, and settles in two to three minutes when the network is functioning normally. Amounts and asset types are hidden by default. Issued assets can represent stablecoins, tokenized securities, and bonds. L-BTC is Liquid Bitcoin: each unit has an equivalent amount of bitcoin secured by the functionary operators.

Members (exchanges, financial institutions, and Bitcoin companies) operate the network. Blockstream is the technical provider, not the sole operator. Bitcoin moves between Bitcoin and Liquid by a two-way peg.

## Where to start

Start with the [official Liquid documentation](https://docs.liquid.net/) and the [Elements project](https://elementsproject.org/), since Liquid is built on top of Elements. If you're issuing an asset, the [Liquid Asset Issuance guide](https://docs.liquid.net/docs/issuance) is the canonical reference. For development, the [Liquid Wallet Kit (LWK)](https://github.com/Blockstream/lwk) gives you a Rust/WASM toolkit for Liquid wallets without needing to run a full node.

This list tracks wallets, libraries, asset platforms, and tools in the Liquid ecosystem.

## Contents
- [Official Resources](#official-resources)
- [Documentation & Guides](#documentation--guides)
- [Network Tools](#network-tools)
- [Asset Management](#asset-management)
- [Development Tools](#development-tools)
- [Libraries](#libraries)
- [Testing Resources](#testing-resources)

## Official Resources
- [Official Software Releases](https://github.com/ElementsProject/elements/releases) - GitHub repository containing official binaries and source code  
- [Liquid Network Website](https://blockstream.com/liquid/) - Official Liquid Network platform by Blockstream  
- [Technical Documentation](https://docs.blockstream.com/liquid/technical_overview.html) - Comprehensive technical overview and specifications  
- [Strong Federations Whitepaper](https://blockstream.com/strong-federations.pdf) - Technical whitepaper explaining Liquid Network architecture

## Documentation & Guides
- [Getting Started with Liquid Network](https://hackernoon.com/getting-started-with-the-liquid-network-c87e2cb5996b) - Beginner's guide to understanding and using Liquid  
- [Asset Labeling Guide](https://medium.com/@gabriele.domenichini/liquid-daemon-3-14-1-23-and-labels-8ad1c06bb93e) - How to properly label assets on Liquid Network  
- [Hardware Node Setup](https://liquid.beer/pub) - Guide for setting up a Liquid Network hardware node  
- [Elements Asset Tutorial](https://github.com/ElementsProject/elements/tree/master/contrib/assets_tutorial) - Tutorial for creating and managing Elements assets  
- [Liquid Introduction Workshop](https://docsend.com/view/gdxtzsz) - Workshop materials from Consensus 2019  
- [Liquid Multisig Guide](https://github.com/Blockstream/liquid_multisig_issuance) - Documentation for implementing multisig issuance

## Explorers
- [Blockstream Explorer](https://blockstream.info/liquid/) - Official block explorer for Liquid Network
- [Liquid.network](https://liquid.network/) - Mempool.space liquid network explorer
- [electrs-liquid-umbrel](https://github.com/4rkad/electrs-liquid-umbrel)![stars](https://img.shields.io/github/stars/4rkad/electrs-liquid-umbrel.svg?style=social) - Electrum server for the Liquid Network — Umbrel community app
- [Enciclopedia](https://github.com/lvaccaro/enciclopedia-rust) - Web-based asset information explorer for the Liquid Network

## Network 
- [Liquid.net Statistics](https://liquid.net/) - Network statistics and monitoring dashboard  
- [Liquid.horse](https://liquid.horse/) - Comprehensive sidechain statistics  
- [LiquidLink](https://github.com/kev-kelv/LiquidLink) - Liquid Network ↔ Stacks liquidity bridge — moves L-BTC into Stacks DeFi with confidential transaction support

## Liquid Network Asset
#### Mainnet
- [Asset Registry JSON](https://assets.blockstream.info/) - Official Blockstream asset registry
- [anchor](https://github.com/0ceanSlim/anchor)![stars](https://img.shields.io/github/stars/0ceanSlim/anchor.svg?style=social) - Immutable, permissionless constant-product AMM for Liquid
- [Production Assets List](https://blockstream.info/liquid/assets) - Human-readable list of all assets
- [Blockstream AMP](https://blockstream.com/amp/) - Asset management platform for institutions
- [AMP Documentation](https://docs.liquid.net/v1/docs/blockstream-amp-overview) - Technical documentation for Blockstream AMP

#### Testnet
- [Testnet Asset Registry](https://assets-testnet.blockstream.info/) - Asset registry for testnet
- [Testnet Blockstream AMP](https://assets.uat.blockstream.com) - Asset management platform for testnet
- [Testnet faucet](https://liquidtestnet.com/faucet) - Liquid network testnet faucet
- [Web wallet](https://liquidwebwallet.org/testnet/) - Liquid web wallet testnet
- [Testnet explorer](https://liquidtestnet.com/explorer) - Testnet explorer for liquid network

## Development Tools
- [deadcat](https://github.com/Resolvr-io/deadcat)![stars](https://img.shields.io/github/stars/Resolvr-io/deadcat.svg?style=social) - prediction markets implemented on liquid network
- [Liquid swap](https://github.com/Blockstream/liquid-swap/)![stars](https://img.shields.io/github/stars/Blockstream/liquid-swap.svg?style=social) - Swap Issued Assets on the Liquid Network using Confidential Transactions
- [Liquid.Coach](https://vulpemventures.github.io/liquid.coach) - Browser-based transaction management tool
- [TDEX](https://tdex.network/) - Trading platform for Liquid Network  
- [Hal](https://github.com/stevenroose/hal/)![stars](https://img.shields.io/github/stars/stevenroose/hal.svg?style=social) - Transaction debugging and creation tool with [hal elements](https://github.com/stevenroose/hal-elements/)
- [Nigiri](https://github.com/vulpemventures/nigiri)![stars](https://img.shields.io/github/stars/vulpemventures/nigiri.svg?style=social) - Docker development environment for Bitcoin, Lightning and Liquid  
- [Liquid-melt](https://github.com/Blockstream/liquid-melt)![stars](https://img.shields.io/github/stars/Blockstream/liquid-melt.svg?style=social) - Tool for importing collectible tokens  
- [Jade Wallet](https://github.com/Blockstream/Jade)![stars](https://img.shields.io/github/stars/Blockstream/Jade.svg?style=social) - Hardware wallet implementation
- [LiquiDEX](https://github.com/RCasatta/LiquiDEX)![stars](https://img.shields.io/github/stars/RCasatta/LiquiDEX.svg?style=social) - Decentralized exchange framework
- [BreezSDK](https://sdk-doc-liquid.breez.technology/) - Breez Liquid sdk for "nodeless" lightning payments
- [boltz-backend](https://github.com/BoltzExchange/boltz-backend)![stars](https://img.shields.io/github/stars/BoltzExchange/boltz-backend.svg?style=social) - Backend for Boltz submarine swaps (supports Liquid Network)
- [covclaim](https://github.com/BoltzExchange/covclaim)![stars](https://img.shields.io/github/stars/BoltzExchange/covclaim.svg?style=social) - Watch the Liquid sidechain and enforce Boltz swaps via covenants
- [AutoLiquid](https://github.com/aeonBTC/AutoLiquid)![stars](https://img.shields.io/github/stars/aeonBTC/AutoLiquid.svg?style=social) - Bitcoin to Liquid Network Peg-in Automation
- [ark-escrow](https://github.com/Antisys/ark-escrow)![stars](https://img.shields.io/github/stars/Antisys/ark-escrow.svg?style=social) - Non-custodial escrow on Liquid with Lightning funding
- [ChainBridge-Swap](https://github.com/diorwave/ChainBridge-Swap)![stars](https://img.shields.io/github/stars/diorwave/ChainBridge-Swap.svg?style=social) - Web-based atomic swap platform for Bitcoin and Liquid Network tokens using HTLC contracts
- [samplicity](https://github.com/gmikeska/samplicity)![stars](https://img.shields.io/github/stars/gmikeska/samplicity.svg?style=social) - Web app for deploying Simplicity-based P2PKH addresses on Elements/Liquid networks
- [Blitz POS](https://github.com/BlitzWallet/blitz-wallet-pos)![stars](https://img.shields.io/github/stars/BlitzWallet/blitz-wallet-pos.svg?style=social) - Point-of-sale online platform for receiving Bitcoin (with Liquid support)
- [LiquidBridge](https://github.com/soluiris/LiquidBridge) - Cross-chain AMM for synthetic swapping of Liquid Network BTC against STX and Stacks-native assets
- [simplicity-attestation](https://github.com/brunocapelao/simplicity-attestation) - On-chain certificate system with hierarchical delegation using Simplicity on Liquid Network
- [price-oracle](https://github.com/BlockstreamResearch/price-oracle)![stars](https://img.shields.io/github/stars/BlockstreamResearch/price-oracle.svg?style=social) - Federated price oracle for the Liquid Network, enforced by Simplicity covenants.
- [simplicity-contracts](https://github.com/BlockstreamResearch/simplicity-contracts)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-contracts.svg?style=social) - SimplicityHL contracts examples — reference implementations for SimplicityHL contracts on Elements/Liquid.
- [simplicity-lending](https://github.com/BlockstreamResearch/simplicity-lending)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-lending.svg?style=social) - A minimal p2p lending protocol written in SimplicityHL.
- [simplicity-lending-v2](https://github.com/BlockstreamResearch/simplicity-lending-v2)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-lending-v2.svg?style=social) - A p2p lending protocol with oracle and liquidations written in SimplicityHL.
- [liq2any](https://github.com/SwapMarket/liq2any)![stars](https://img.shields.io/github/stars/SwapMarket/liq2any.svg?style=social) - Non-custodial Liquid USDt swaps to Polygon, plus L-BTC trades on Liquid mainnet.
- [simplicity-opt](https://github.com/notnout/simplicity-opt)![stars](https://img.shields.io/github/stars/notnout/simplicity-opt.svg?style=social) - Compile-time optimizer that rewrites Simplicity programs to cut Liquid transaction weight.
- [go-simplicity](https://github.com/0ceanSlim/go-simplicity)![stars](https://img.shields.io/github/stars/0ceanSlim/go-simplicity.svg?style=social) - Go transpiler to SimplicityHL with Elements amount and issuance jets and a CLI.


### Libraries
- [Libwally-core](https://github.com/ElementsProject/libwally-core)![stars](https://img.shields.io/github/stars/ElementsProject/libwally-core.svg?style=social) - C/C++ library with Python, Java, and JavaScript bindings
- [Rust-elements](https://github.com/ElementsProject/rust-elements)![stars](https://img.shields.io/github/stars/ElementsProject/rust-elements.svg?style=social) - Rust implementation for Liquid/Elements
- [Rust-liquid-rpc](https://github.com/stevenroose/rust-liquid-rpc)![stars](https://img.shields.io/github/stars/stevenroose/rust-liquid-rpc.svg?style=social) - Rust RPC interface for liquidd
- [go-elements](https://github.com/vulpemventures/go-elements)![stars](https://img.shields.io/github/stars/vulpemventures/go-elements.svg?style=social) - Go support for Liquid transactions
- [liquidjs-lib](https://github.com/provable-things/liquidjs-lib)![stars](https://img.shields.io/github/stars/provable-things/liquidjs-lib.svg?style=social) - JavaScript library for Liquid Network
- [python-elementstx](https://github.com/Simplexum/python-elementstx)![stars](https://img.shields.io/github/stars/Simplexum/python-elementstx.svg?style=social) - Python library for Elements transactions
- [LWK](https://github.com/blockstream/lwk)![stars](https://img.shields.io/github/stars/blockstream/lwk.svg?style=social) - Rust libraries with bindings in Swift, Kotlin, Python, C#, Dart, React Native, WASM.
- [Smplx](https://github.com/BlockstreamResearch/smplx)![stars](https://img.shields.io/github/stars/BlockstreamResearch/smplx.svg?style=social) - Fast, ux-first simplicity development framework in Rust 
- [lwk-dart](https://github.com/SatoshiPortal/lwk-dart)![stars](https://img.shields.io/github/stars/SatoshiPortal/lwk-dart.svg?style=social) - Dart/Flutter bindings for Blockstream's Liquid Wallet Kit
- [simplicity](https://github.com/hazbase/simplicity)![stars](https://img.shields.io/github/stars/hazbase/simplicity.svg?style=social) -Typescript SDK for Simplicity on Liquid by hazbase
- [secp256k1-zkp](https://github.com/BlockstreamResearch/secp256k1-zkp)![stars](https://img.shields.io/github/stars/BlockstreamResearch/secp256k1-zkp.svg?style=social) - A fork of libsecp256k1 with support for advanced features such as Confidential Assets and MuSig2
- [rust-simplicity](https://github.com/BlockstreamResearch/rust-simplicity)![stars](https://img.shields.io/github/stars/BlockstreamResearch/rust-simplicity.svg?style=social) - Rust library for constructing and analyzing Simplicity programs on Liquid.
- [SimplicityHL](https://github.com/BlockstreamResearch/SimplicityHL)![stars](https://img.shields.io/github/stars/BlockstreamResearch/SimplicityHL.svg?style=social) - High-level language that compiles to Simplicity bytecode.
- [rust-secp256k1-zkp](https://github.com/BlockstreamResearch/rust-secp256k1-zkp)![stars](https://img.shields.io/github/stars/BlockstreamResearch/rust-secp256k1-zkp.svg?style=social) - Rust bindings for libsecp256k1-zkp — Confidential Assets and MuSig2 primitives powering Liquid.
- [EmVault](https://github.com/gmikeska/emvault)![stars](https://img.shields.io/github/stars/gmikeska/emvault.svg?style=social) - Open-source Rust multisig custody library for Bitcoin and Liquid, created by the Emerald Foundation.

### Testing Resources
- [Testnet Faucet](https://faucet.vulpem.com) - Get testnet L-BTC, USDt, and LCAD  
- [Liquid.beer Demo](https://liquid.beer/) - Demo assets and testing platform  
- [Liquid Testnet Portal](https://liquidtestnet.com/) - Testnet development environment
- [lt4](https://kitchen.anyone.eu.org/lt4/) - Unofficial liquid testnet based on testnet4 

## Wallets
- [Marina](https://github.com/vulpemventures/marina) - Browser extension wallet
- [Jade](https://blockstream.com/jade/) - Hardware wallet supporting Liquid Network
- [Green](https://blockstream.com/app/) - Blockstream's Green wallet  
- [Aqua](https://aqua.net/) - JAN3 wallet for Bitcoin and Liquid
- [Bull Bitcoin](https://wallet.bullbitcoin.com/en) - Bull Bitcoin wallet
- [SideSwap](https://sideswap.io/) - Wallet for managing assets
- [IbisWallet](https://github.com/aeonBTC/IbisWallet)![stars](https://img.shields.io/github/stars/aeonBTC/IbisWallet.svg?style=social) - Android Bitcoin wallet with Liquid Network support
- [Anser](https://github.com/riccardobl/anser-liquid)![stars](https://img.shields.io/github/stars/riccardobl/anser-liquid.svg?style=social) - Client-side web app using Alby extension for Liquid Network
- [humid](https://github.com/BlockstreamResearch/humid)![stars](https://img.shields.io/github/stars/BlockstreamResearch/humid.svg?style=social) - Simplicity-first browser extension wallet for Liquid.
- [GroupVault](https://groupvault.io) - Multisig custody platform for groups and individuals, with Bitcoin and Liquid vaults, hardware-wallet signing and signer rotation.

## Community 
- [Liquid Dev telegram](https://t.me/liquid_devel)
- [liquid.net community](https://community.liquid.net/home)

## Related Resources

To explore other aspects of freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr, including projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://www.dlc.wiki) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://www.lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators.

## Contributing

If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/awesome-liquid-network).

This resource guide is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable for the Lightning Network community.
