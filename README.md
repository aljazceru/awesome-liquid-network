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
- [Explorers](#explorers)
- [Network](#network)
- [Liquid Network Asset](#liquid-network-asset)
- [Development Tools](#development-tools)
- [Libraries](#libraries)
- [Testing Resources](#testing-resources)
- [Wallets](#wallets)
- [Community](#community)
- [Related Resources](#related-resources)

## Official Resources
- [Official Software Releases](https://github.com/ElementsProject/elements/releases) - GitHub repository containing official binaries and source code  
- [Liquid Network Website](https://blockstream.com/developer) - Official Liquid Network platform by Blockstream  
- [Technical Documentation](https://docs.liquid.net/docs/technical-overview) - Comprehensive technical overview and specifications  
- [Strong Federations Whitepaper](https://blockstream.com/strong-federations.pdf) - Technical whitepaper explaining Liquid Network architecture

## Documentation & Guides
- [Getting Started with Liquid Network](https://hackernoon.com/getting-started-with-the-liquid-network-c87e2cb5996b) - Beginner's guide to understanding and using Liquid  
- [Asset Labeling Guide](https://medium.com/@gabriele.domenichini/liquid-daemon-3-14-1-23-and-labels-8ad1c06bb93e) - How to properly label assets on Liquid Network  
- [Hardware Node Setup](https://liquid.beer/pub) - Guide for setting up a Liquid Network hardware node  
- [Elements Asset Tutorial](https://github.com/ElementsProject/elements/tree/master/contrib/assets_tutorial) - Tutorial for creating and managing Elements assets  
- [Liquid Introduction Workshop](https://docsend.com/view/gdxtzsz) - Workshop materials from Consensus 2019  
- [Liquid Multisig Guide](https://github.com/Blockstream/liquid_multisig_issuance) - Documentation for implementing multisig issuance
- [Simplicity Documentation](https://docs.simplicity-lang.org/) - Official documentation for the Simplicity smart contract language and SimplicityHL
- [Simplicity](https://github.com/BlockstreamResearch/simplicity)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity.svg?style=social) - Simplicity, a formally specified smart contract language for Liquid
- [Elements Improvement Proposals](https://github.com/ElementsProject/ELIPs)![stars](https://img.shields.io/github/stars/ElementsProject/ELIPs.svg?style=social) - ELIPs documenting Elements/Liquid protocol and wallet standards
- [SimplicityHL CLI quickstart](https://github.com/BlockstreamResearch/simplicity-demo)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-demo.svg?style=social) - Quickstart tutorial for a first SimplicityHL transaction on Liquid Testnet
- [Simplicity Workshop Codespace](https://github.com/Blockstream/simplicity-codespace)![stars](https://img.shields.io/github/stars/Blockstream/simplicity-codespace.svg?style=social) - GitHub Codespace workshop for writing and deploying Simplicity contracts on Liquid Testnet
- [Simplicity CTF](https://github.com/Arvolear/simplicity-ctf)![stars](https://img.shields.io/github/stars/Arvolear/simplicity-ctf.svg?style=social) - Capture-the-flag challenge that unlocks a Simplicity contract pair on Liquid

## Explorers
- [Blockstream Explorer](https://blockstream.info/liquid/) - Official block explorer for Liquid Network
- [Liquid.network](https://liquid.network/) - Mempool.space liquid network explorer
- [electrs-liquid-umbrel](https://github.com/4rkad/electrs-liquid-umbrel)![stars](https://img.shields.io/github/stars/4rkad/electrs-liquid-umbrel.svg?style=social) - Electrum server for the Liquid Network — Umbrel community app
- [Enciclopedia](https://github.com/lvaccaro/enciclopedia-rust) - Web-based asset information explorer for the Liquid Network
- [Esplora](https://github.com/Blockstream/esplora)![stars](https://img.shields.io/github/stars/Blockstream/esplora.svg?style=social) - Open-source block explorer and API for Bitcoin and Liquid

## Network
- [Liquid.net Statistics](https://liquid.net/) - Network statistics and monitoring dashboard  
- [Liquid.horse](https://liquid.horse/) - Comprehensive sidechain statistics  
- [LiquidLink](https://github.com/kev-kelv/LiquidLink) - Liquid Network ↔ Stacks liquidity bridge — moves L-BTC into Stacks DeFi with confidential transaction support

## Liquid Network Asset
#### Mainnet
- [Asset Registry JSON](https://assets.blockstream.info/) - Official Blockstream asset registry
- [anchor](https://github.com/0ceanSlim/anchor)![stars](https://img.shields.io/github/stars/0ceanSlim/anchor.svg?style=social) - Immutable, permissionless constant-product AMM for Liquid
- [Production Assets List](https://blockstream.info/liquid/assets) - Human-readable list of all assets
- [Blockstream AMP](https://blockstream.com/tokenization) - Asset management platform for institutions
- [AMP Documentation](https://docs.liquid.net/v1/docs/blockstream-amp-overview) - Technical documentation for Blockstream AMP
- [Liquid Asset Registry v2](https://github.com/Blockstream/asset_registry_v2)![stars](https://img.shields.io/github/stars/Blockstream/asset_registry_v2.svg?style=social) - Source for Blockstream's official Liquid asset registry
- [DAMP](https://blockstreamresearch.github.io/damp/) - Experimental decentralized asset management protocol for regulated assets on Liquid testnet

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
- [Hal](https://github.com/stevenroose/hal/)![stars](https://img.shields.io/github/stars/stevenroose/hal.svg?style=social) - Transaction debugging and creation tool with [hal elements](https://github.com/ElementsProject/hal-elements)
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
- [simplicity-attestation](https://github.com/Noviuz/simplicity-attestation) - On-chain certificate system with hierarchical delegation using Simplicity on Liquid Network
- [price-oracle](https://github.com/BlockstreamResearch/price-oracle)![stars](https://img.shields.io/github/stars/BlockstreamResearch/price-oracle.svg?style=social) - Federated price oracle for the Liquid Network, enforced by Simplicity covenants.
- [simplicity-contracts](https://github.com/BlockstreamResearch/simplicity-contracts)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-contracts.svg?style=social) - SimplicityHL contracts examples — reference implementations for SimplicityHL contracts on Elements/Liquid.
- [simplicity-lending](https://github.com/BlockstreamResearch/simplicity-lending)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-lending.svg?style=social) - A minimal p2p lending protocol written in SimplicityHL.
- [simplicity-lending-v2](https://github.com/BlockstreamResearch/simplicity-lending-v2)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-lending-v2.svg?style=social) - A p2p lending protocol with oracle and liquidations written in SimplicityHL.
- [Simplicity IDE](https://ide.simplicity-lang.org/) - Browser IDE for writing and testing SimplicityHL contracts
- [simplicity-webide](https://github.com/BlockstreamResearch/simplicity-webide)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-webide.svg?style=social) - Source for the browser-based SimplicityHL IDE
- [simplicityhl-lsp](https://github.com/BlockstreamResearch/simplicityhl-lsp)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicityhl-lsp.svg?style=social) - Language server for SimplicityHL
- [simplicityhl-vscode](https://github.com/BlockstreamResearch/simplicityhl-vscode)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicityhl-vscode.svg?style=social) - VS Code extension for SimplicityHL
- [SimplicityHL for JetBrains IDEs](https://github.com/KyrylR/simplicity-intellij-plugin)![stars](https://img.shields.io/github/stars/KyrylR/simplicity-intellij-plugin.svg?style=social) - JetBrains plugin for Simplicity and SimplicityHL
- [simfmt](https://github.com/BlockstreamResearch/simfmt)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simfmt.svg?style=social) - Formatter for SimplicityHL source code
- [hal-simplicity](https://github.com/BlockstreamResearch/hal-simplicity)![stars](https://img.shields.io/github/stars/BlockstreamResearch/hal-simplicity.svg?style=social) - hal-elements fork with Simplicity support for inspecting and building Liquid transactions
- [simplicityhl-toolchain](https://github.com/BlockstreamResearch/simplicityhl-toolchain)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicityhl-toolchain.svg?style=social) - GitHub Action that installs the Simplex/SimplicityHL toolchain
- [smplx-template](https://github.com/Arvolear/smplx-template)![stars](https://img.shields.io/github/stars/Arvolear/smplx-template.svg?style=social) - Starter template for Smplx Simplicity projects
- [simplicity-opt](https://github.com/notnout/simplicity-opt)![stars](https://img.shields.io/github/stars/notnout/simplicity-opt.svg?style=social) - Compile-time e-graph optimizer for Simplicity/SimplicityHL targeting Liquid transaction weight
- [bitcoin-stack](https://github.com/viniciusparede/bitcoin-stack)![stars](https://img.shields.io/github/stars/viniciusparede/bitcoin-stack.svg?style=social) - Docker Compose stack running Bitcoin Core and Elements (Liquid) over Tor
- [Waterfalls](https://github.com/Blockstream/waterfalls)![stars](https://img.shields.io/github/stars/Blockstream/waterfalls.svg?style=social) - Descriptor scanning server for Bitcoin and Liquid light-client wallets
- [Mosaik](https://github.com/kaleidoswap/mosaik)![stars](https://img.shields.io/github/stars/kaleidoswap/mosaik.svg?style=social) - DEX on Liquid where every order is a self-enforcing Simplicity covenant
- [Simplicity DEX](https://github.com/Blockstream/simplicity-dex)![stars](https://img.shields.io/github/stars/Blockstream/simplicity-dex.svg?style=social) - Options trading on Liquid using Simplicity contracts
- [simplicity-prediction-market](https://github.com/BlockstreamResearch/simplicity-prediction-market)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-prediction-market.svg?style=social) - Liquid Testnet prediction market settled by a Simplicity price oracle
- [STYX](https://github.com/standardsats/styx-cdp)![stars](https://img.shields.io/github/stars/standardsats/styx-cdp.svg?style=social) - Collateralized debt position protocol on Liquid built with Simplicity covenants
- [Simplicity Native Multisig](https://github.com/BlockstreamResearch/simplicity-native-multisig)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-native-multisig.svg?style=social) - Multisig implemented as Simplicity contracts, with web interface
- [simplicity-multisig](https://github.com/Arvolear/simplicity-multisig)![stars](https://img.shields.io/github/stars/Arvolear/simplicity-multisig.svg?style=social) - Permissionless on-chain Simplicity multisig with formal verification
- [Simplicity Unchained](https://github.com/BlockstreamResearch/simplicity-unchained)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-unchained.svg?style=social) - Co-signing oracle that enforces Simplicity spending policies
- [Simplicity Unchained web demo](https://github.com/BlockstreamResearch/simplicity-unchained-web-demo)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicity-unchained-web-demo.svg?style=social) - Browser demo for creating and spending Simplicity Unchained contracts on test networks
- [lending-no-indexer](https://github.com/ivanlele/lending-no-indexer)![stars](https://img.shields.io/github/stars/ivanlele/lending-no-indexer.svg?style=social) - Proof of concept for a Simplicity lending session on Liquid using only a wallet and an Electrum/Esplora server
- [txmanifest-wallet](https://github.com/stringhandler/txmanifest-wallet)![stars](https://img.shields.io/github/stars/stringhandler/txmanifest-wallet.svg?style=social) - Wallet that builds Liquid transactions from JSON manifests describing SimplicityHL covenants
- [simple-groth16](https://github.com/BlockstreamResearch/simple-groth16)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simple-groth16.svg?style=social) - Groth16 SNARK verifiers in Simplicity that can spend Liquid outputs
- [simplicity-bn254](https://github.com/distributed-lab/simplicity-bn254)![stars](https://img.shields.io/github/stars/distributed-lab/simplicity-bn254.svg?style=social) - BN254 curve implementation in SimplicityHL
- [pq-liquid-wallet](https://github.com/smeneguz/pq-liquid-wallet)![stars](https://img.shields.io/github/stars/smeneguz/pq-liquid-wallet.svg?style=social) - Liquid testnet wallet locking coins under a Simplicity covenant gated by Lamport signatures
- [DeadDrop Vault](https://github.com/Jamesuchechi/deaddrop-vault)![stars](https://img.shields.io/github/stars/Jamesuchechi/deaddrop-vault.svg?style=social) - Time-locked inheritance and recovery contract on Liquid written in SimplicityHL
- [LicenseLoop](https://github.com/GiacomoScagliola/BlockstreamTurinHackaton_UniTOTeam)![stars](https://img.shields.io/github/stars/GiacomoScagliola/BlockstreamTurinHackaton_UniTOTeam.svg?style=social) - Digital-license marketplace on Liquid backed by a Simplicity resale covenant
- [Partnerfy](https://github.com/luca0x46/Partnerfy)![stars](https://img.shields.io/github/stars/luca0x46/Partnerfy.svg?style=social) - Desktop app for Simplicity covenant multisig and voucher contracts on Liquid Testnet
- [rgb-on-liquid-spike](https://github.com/kaleidoswap/rgb-on-liquid-spike)![stars](https://img.shields.io/github/stars/kaleidoswap/rgb-on-liquid-spike.svg?style=social) - Proof of concept running RGB assets natively on Liquid
- [AnySwap](https://github.com/Blockstream/anyswap)![stars](https://img.shields.io/github/stars/Blockstream/anyswap.svg?style=social) - SDKs for swaps between Lightning and on-chain Bitcoin or Liquid
- [Boltz BTCPay Plugin (Liquid)](https://github.com/BoltzExchange/btcpay-plugin-liquid)![stars](https://img.shields.io/github/stars/BoltzExchange/btcpay-plugin-liquid.svg?style=social) - BTCPay Server plugin for accepting Lightning payments with Liquid support
- [sideswap_rust](https://github.com/sideswap-io/sideswap_rust)![stars](https://img.shields.io/github/stars/sideswap-io/sideswap_rust.svg?style=social) - Rust library and toolkit for SideSwap dealers and Liquid swaps


### Libraries
- [Libwally-core](https://github.com/ElementsProject/libwally-core)![stars](https://img.shields.io/github/stars/ElementsProject/libwally-core.svg?style=social) - C/C++ library with Python, Java, and JavaScript bindings
- [Rust-elements](https://github.com/ElementsProject/rust-elements)![stars](https://img.shields.io/github/stars/ElementsProject/rust-elements.svg?style=social) - Rust implementation for Liquid/Elements
- [Rust-liquid-rpc](https://github.com/stevenroose/rust-liquid-rpc)![stars](https://img.shields.io/github/stars/stevenroose/rust-liquid-rpc.svg?style=social) - Rust RPC interface for liquidd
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
- [elements-miniscript](https://github.com/ElementsProject/elements-miniscript)![stars](https://img.shields.io/github/stars/ElementsProject/elements-miniscript.svg?style=social) - rust-miniscript fork for Elements/Liquid descriptors and spending policies
- [simplicityhl-std](https://github.com/BlockstreamResearch/simplicityhl-std)![stars](https://img.shields.io/github/stars/BlockstreamResearch/simplicityhl-std.svg?style=social) - Standard library for SimplicityHL contracts
- [lwk-swift](https://github.com/Blockstream/lwk-swift)![stars](https://img.shields.io/github/stars/Blockstream/lwk-swift.svg?style=social) - Official Swift bindings for the Liquid Wallet Kit
- [lwk-rn](https://github.com/Blockstream/lwk-rn)![stars](https://img.shields.io/github/stars/Blockstream/lwk-rn.svg?style=social) - React Native module for the Liquid Wallet Kit
- [wdk-wallet-liquid](https://github.com/kaleidoswap/wdk-wallet-liquid)![stars](https://img.shields.io/github/stars/kaleidoswap/wdk-wallet-liquid.svg?style=social) - WDK wallet adapter for Liquid built on LWK
- [liquid-notary](https://github.com/gmikeska/liquid-notary)![stars](https://img.shields.io/github/stars/gmikeska/liquid-notary.svg?style=social) - Rust library to write and read SHA-256 commitments in Liquid OP_RETURN outputs
- [CALLA](https://github.com/BlockstreamResearch/calla)![stars](https://img.shields.io/github/stars/BlockstreamResearch/calla.svg?style=social) - Research on post-quantum confidential assets
- [wallet-session](https://github.com/BlockstreamResearch/wallet-session)![stars](https://img.shields.io/github/stars/BlockstreamResearch/wallet-session.svg?style=social) - Post-quantum encrypted channel between a dApp and a Liquid wallet

### Testing Resources
- [Testnet Faucet](https://faucet.vulpem.com) - Get testnet L-BTC, USDt, and LCAD  
- [Liquid.beer Demo](https://liquid.beer/) - Demo assets and testing platform  
- [Liquid Testnet Portal](https://liquidtestnet.com/) - Testnet development environment
- [lt4](https://kitchen.anyone.eu.org/lt4/) - Unofficial liquid testnet based on testnet4 

## Wallets
- [Jade](https://blockstream.com/jade/) - Hardware wallet supporting Liquid Network
- [Green](https://blockstream.com/app/) - Blockstream's Green wallet  
- [Aqua](https://aqua.net/) - Aqua wallet 
- [Bull Bitcoin](https://wallet.bullbitcoin.com/en) - Bull Bitcoin wallet
- [SideSwap](https://sideswap.io/) - Wallet for managing assets
- [IbisWallet](https://github.com/aeonBTC/IbisWallet)![stars](https://img.shields.io/github/stars/aeonBTC/IbisWallet.svg?style=social) - Android Bitcoin wallet with Liquid Network support
- [Anser](https://github.com/riccardobl/anser-liquid)![stars](https://img.shields.io/github/stars/riccardobl/anser-liquid.svg?style=social) - Client-side web app using Alby extension for Liquid Network
- [humid](https://github.com/BlockstreamResearch/humid)![stars](https://img.shields.io/github/stars/BlockstreamResearch/humid.svg?style=social) - Simplicity-first browser extension wallet for Liquid.
- [GroupVault](https://groupvault.io) - Multisig custody platform for groups and individuals, with Bitcoin and Liquid vaults, hardware-wallet signing and signer rotation.
- [Jetty Wallet](https://github.com/Arvolear/jetty-wallet)![stars](https://img.shields.io/github/stars/Arvolear/jetty-wallet.svg?style=social) - Simplicity-focused wallet for Liquid
- [SideSwap Client](https://github.com/sideswap-io/sideswapclient)![stars](https://img.shields.io/github/stars/sideswap-io/sideswapclient.svg?style=social) - Open-source SideSwap wallet and atomic swap client for Liquid
- [Liquid Ledger App](https://github.com/Blockstream/liquid-app)![stars](https://img.shields.io/github/stars/Blockstream/liquid-app.svg?style=social) - Liquid Network application for Ledger hardware wallets
- [lqmassive](https://github.com/SatoshiPortal/lqmassive)![stars](https://img.shields.io/github/stars/SatoshiPortal/lqmassive.svg?style=social) - Desktop rescue tool that sweeps all L-BTC from a Liquid wallet via a Waterfalls indexer
- [KaleidoSwap Extension](https://github.com/kaleidoswap/web-extension)![stars](https://img.shields.io/github/stars/kaleidoswap/web-extension.svg?style=social) - Multi-protocol browser wallet extension with Liquid support

## Community
- [Liquid Dev telegram](https://t.me/liquid_devel)
- [liquid.net community](https://community.liquid.net/home)
- [Simplicity Community](https://community.simplicity-lang.org/) - Forum for Simplicity and SimplicityHL developers
- [Simplicity Telegram](https://t.me/simplicity_community) - Simplicity community chat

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
