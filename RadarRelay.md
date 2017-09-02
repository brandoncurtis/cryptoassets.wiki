## What is the RadarRelay Exchange?

RadarRelay is a trustless exchange built on the [Øx protocol](/0x).

RadarRelay will allow users to trade ERC-20 tokens (Ethereum network tokens like Augur, OmiseGo, Golem, &etc) without trusting eachother or RadarRelay.

[[_TOC_]]

+ [RadarRelay site](https://radarrelay.com/)
  + the team is active on [Twitter](https://twitter.com/RadarRelay) and [Medium](https://medium.com/@radarrelay) and has a Slack community

## Exchange Beta

The RadarRelay beta launched on September 1st, 2017 on Ethereum's Kovan Testnet.
+ this beta is purely for testing purposes using Kovan Testnet tokens
+ the Kovan Testnet beta will allow users to experiment with RadarRelay and the devs to fix bugs
+ the RadarRelay beta will launch on Ethereum Mainnet for trading with real money
+ The RadarRelay Mainnet beta release does not yet have a launch date

### Technical Details

The Øx protocol is primarily powered by two Ethereum smart contracts.  On the Kovan Testnet, these are:
+ Øx exchange: [0x90Fe2Af704B34E0224bF2299C838E04d4Dcf1364][add-exchange]
+ ZRX token:   [0x6Ff6C0Ff1d68b964901F986d4C9FA3ac68346570][add-zrx]

When you use RadarRelay, your address will also transact with the token smart contract for each token that you trade.  On the Kovan Testnet, these are:

+ *Wrapped Eth WETH* [0x05d090b51c40b020eab3bfcb6a2dff130df22e9c][add-weth]
+ *MakerDAO MKR* [0x1dad4783cf3fe3085c1426157ab175a6119a04ba][add-mkr]
+ *Øx Project ZRX* [0x6ff6c0ff1d68b964901f986d4c9fa3ac68346570][add-zrx]
+ *Augur REP* [0xb18845c260f680d5b9d84649638813e342e4f8c9][add-rep]
+ *DigixDAO DGD* [0xeee3870657e4716670f185df08652dd848fe8f7e][add-dgd]
+ *Melon MLN* [0x323b5d4c32345ced77393b3530b1eed0f346429d][add-mln]
+ *Golem GNT* [0xef7fff64389b814a946f3e92105513705ca6b990][add-gnt]

### Reversing Accidental Mainnet Transactions

The RadarRelay beta is initially only available on the Kovan testnet.  If you try to use RadarRelay with Ethereum Mainnet, it will let you know that this is invalid.

However, the interface _will_ allow you to wrap your Mainnet Ethereum tokens into Wrapped ETH (WETH) ([read more about WETH](https://weth.io)).  Unfortunately the RadarRelay interface won't show you your Mainnet WETH balance, but don't worry - your tokens aren't lost.

If you inspect your address in etherscan.io, your ETH-WETH wrapping transactions interact with the WETH wrapping contract ([0x2956356cd2a2bf3202f771f50d3d14a367b48070][add-mainnet-weth] on Mainnet).

[add-mainnet-weth]: https://etherscan.io/address/0x2956356cd2a2bf3202f771f50d3d14a367b48070
[add-weth]: https://kovan.etherscan.io/address/0x05d090b51c40b020eab3bfcb6a2dff130df22e9c
[add-mkr]: https://kovan.etherscan.io/address/0x1dad4783cf3fe3085c1426157ab175a6119a04ba
[add-rep]: https://kovan.etherscan.io/address/0xb18845c260f680d5b9d84649638813e342e4f8c9
[add-dgd]: https://kovan.etherscan.io/address/0xeee3870657e4716670f185df08652dd848fe8f7e
[add-mln]: https://kovan.etherscan.io/address/0x323b5d4c32345ced77393b3530b1eed0f346429d
[add-gnt]: https://kovan.etherscan.io/address/0xef7fff64389b814a946f3e92105513705ca6b990
[add-exchange]: https://kovan.etherscan.io/address/0x90Fe2Af704B34E0224bF2299C838E04d4Dcf1364#code
[add-zrx]: https://kovan.etherscan.io/address/0x6Ff6C0Ff1d68b964901F986d4C9FA3ac68346570#code