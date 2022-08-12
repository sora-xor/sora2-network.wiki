## Testnet Bridge Endpoints

* `wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp`
* [rpc.framenode-1.b1.stg1.sora2.soramitsu.co.jp](http://rpc.framenode-1.b1.stg1.sora2.soramitsu.co.jp/)
* [Polkadot.js/apps framenode-1](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fws.framenode-1.b1.stg1.sora2.soramitsu.co.jp#/explorer) 
* `wss://ws.framenode-2.b1.stg1.sora2.soramitsu.co.jp`
* [rpc.framenode-2.b1.stg1.sora2.soramitsu.co.jp](http://rpc.framenode-2.b1.stg1.sora2.soramitsu.co.jp/)
* [Polkadot.js/apps framenode-2](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fws.framenode-2.b1.stg1.sora2.soramitsu.co.jp#/explorer)
* `wss://ws.framenode-3.b1.stg1.sora2.soramitsu.co.jp`
* [rpc.framenode-3.b1.stg1.sora2.soramitsu.co.jp](http://rpc.framenode-3.b1.stg1.sora2.soramitsu.co.jp/)
* [Polkadot.js/apps framenode-3](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fws.framenode-3.b1.stg1.sora2.soramitsu.co.jp#/explorer)



Mordor network (chainId = 63) [Link](https://core-geth.org/contribute-to-mordor)

## Bridge contracts

* BeefyLightClient: `0x93a668Afa9055235c27FE017bE510e3BeA68297E`
* Bitfield: `0xd6eC25735308cBC8370dd83Bbd14d069AbC61d24`
* ERC20App: `0x42d90437f0a0D9a97D71a909B740f4A4E7Ad783F`
* ETHApp: `0xf5Aa7f6E47d37133612a80432141C0EFDD4cd77C`
* InboundChannel: `0xa1BB118A2912D536E292EFeD93c7b70Ab4dc8f89`
* MerkleProof: `0xd960Da7cB929758B033ff25C02a9C071d0d08DC2`
* MigrationApp: `0xB95E6f19dB0AF089Af28cF76D40336147eA8CDC7`
* OutboundChannel: `0x3B7A22BCF40910C2e98CC6017E7390900B726b9a`
* ScaleCodec: `0x5ae337AC707E579f55cD8A9d35d522CE9064E7E1`
* SidechainApp: `0xFE0016cB30cEAe9bf0F0893A4A5917c74B9E58c7`
* SimplifiedMMRVerification: `0xe3c8D6F7503c95E1D757b01581aFBC9e8FbD3E60`
* ValidatorRegistry: `0x6c36Bf19801F10104C3e00ed0aDE9b5e75362552`

## Test tokens

**FTT (First Test Token):** `0x7b265A1D3Dd484CE4295144f65bCedCBfb35427b`

**STT(Second Test Token):** `0x8332289B3fA4278FbCf737E1E7F5f4c8BE8f1052`


# How to run the Trustless EVM Bridge Relayer

**Docker**

`docker run --rm -e "RUST_LOG=relayer=debug,info" --entrypoint relayer sora2/substrate:bridge --help`

**Build from source**

`cargo build --release --bin relayer`
`./target/release/relayer --help`

## Transfers

We will use BRIDGE STAGE environment endpoint as example

**Transfer ETH(Mordor) tokens from Ethereum to Sora**

`relayer --ethereum-url https://www.ethercluster.com/mordor --substrate-url wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp:443 --ethereum-key your_ethereum_private_key bridge transfer-to-sora --asset-id 0x0200070000000000000000000000000000000000000000000000000000000000 --recipient your_account_id_in_sora_network --amount 1000000000000000000`

**Transfer ERC20 tokens from Ethereum to Sora**

We will use **FTT(First Test Token)** for example. The relayer will automatically mint this token and approve transfer to bridge contract.

You can find **asset_id** for your token using **polkadot.js/apps->developer->chain state->erc20App.assetsByAddresses**

`relayer --ethereum-url https://www.ethercluster.com/mordor --substrate-url wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp:443 --ethereum-key your_ethereum_private_key bridge transfer-to-sora --asset-id 0x005963f9e01c987ae213bca46603d8b569ebbf91d3c52ab59207d7e4dae87bff --recipient your_account_id_in_sora_network --amount 1000000000000000000`

**Transfer tokens from Sora to Ethereum**

For example, send some XOR to Ethereum. Derive path for your account can be your account seed, for example

`relayer --ethereum-url https://www.ethercluster.com/mordor --substrate-url wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp:443 --substrate-key derive_path_for_your_sora_account bridge transfer-to-sora --asset-id 0x0200000000000000000000000000000000000000000000000000000000000000 --recipient your_ethereum_address --amount 1000000000000000000`



## Relay messages

**Ethereum → Sora**

You’ll need at least 10GB of space on disk with path_for_dag_cache

`relayer --ethereum-url https://www.ethercluster.com/mordor --substrate-url wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp:443 --substrate-key derive_path_for_your_sora_account bridge relay ethereum --base-path path_for_dag_cache`

**Sora → Ethereum**

`relayer --ethereum-url https://www.ethercluster.com/mordor --substrate-url wss://ws.framenode-1.b1.stg1.sora2.soramitsu.co.jp:443 --ethereum-key your_ethereum_private_key bridge relay substrate`