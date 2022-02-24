# Link
## Admin
[logic](https://testnet.arbiscan.io/address/0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76)

## DevArbitrum
[proxy](https://testnet.arbiscan.io/address/0xc28BBE3B5ec1b06FDe258864f12c1577DaDFadDC)

## AddressRegistry
[proxy](https://testnet.arbiscan.io/address/0x519d5e729fbE6B3e4607260413Fb684759612465)

## Lockup
[proxy](https://testnet.arbiscan.io/address/0x4944CA0423f42DF7c77ad8Cd53F30f31A097F4fa)

## MetricsFactory
[proxy](https://testnet.arbiscan.io/address/0x650663aD898A018cca44Ac224Be2286D14B7421d)

## marketFactory
[proxy](https://testnet.arbiscan.io/address/0x6EA7a231dc747fBEf931639B15908625f31287bf)

## PropertyFactory
[proxy](https://testnet.arbiscan.io/address/0x66446E01c5a2fdA8FC5Af640a12E66c078903487)

## STokensManager
[proxy](https://testnet.arbiscan.io/address/0xe45d65c6d6aA3e2a4c8aAcc0C8153778663fe794)

## GitHub market
[market](https://testnet.arbiscan.io/address/0xeb85170bce4ea8a9ca0fb5b6620ab74ef111a50c)<br>
[behavior proxy](https://testnet.arbiscan.io/address/0x377B7d9C2DA6eD293EA62d2bCdA1cF54009751F8)<br>
[behavior logic](https://testnet.arbiscan.io/address/0x1cf5a65d5594c507d797c855d71cf5524b15a639)

## Youtube market
[market](https://testnet.arbiscan.io/address/0x53f8A1DEe0aF272d995aF1e206116172c00f2eb4)<br>
[behavior proxy](https://testnet.arbiscan.io/address/0x9bCb3F85b0b01968F5e0100652a53958c8558452)<br>

## Discord market
[market](https://testnet.arbiscan.io/address/0xc3af4341f71efd7f74523d4cd9ed87f36ed75a99)
[behavior proxy](https://testnet.arbiscan.io/address/0x78D3dA4dAFB2c51C0Ee7e598C871ce4d73cF728e)<br>




# Admin
```
Starting migrations...
======================
> Network name:    'arbitrum_testnet'
> Network id:      421611
> Block gas limit: 57169557 (0x3685695)


1_deploy-admin.js
=================

   Replacing 'DevAdmin'
   --------------------
   > transaction hash:    0xb38391570cf8637b500d7d7f7f940a59282a19fb5d809728cda5edb11535135a
   > Blocks: 0            Seconds: 0
   > contract address:    0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
   > block number:        5600774
   > block timestamp:     1634259022
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4634334655646
   > gas used:            4321334 (0x41f036)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0000872909468 ETH

admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0000872909468 ETH
```

# Address Registry
```
2_deploy-address-registry.js
============================

   Replacing 'AddressRegistry'
   ---------------------------
   > transaction hash:    0xadfab5d925b329febbb1971cf49938e6344d71a8f2e7f9f607b0dbe748d19ac1
   > Blocks: 0            Seconds: 0
   > contract address:    0xE75929F46355ad8C5C558755D836364f119BdB22
   > block number:        5600783
   > block timestamp:     1634259022
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.463390494953
   > gas used:            4254516 (0x40eb34)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0000859412232 ETH

logic address:0xE75929F46355ad8C5C558755D836364f119BdB22
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xa86a91c7a6a9e09bf13262b0b4a3bf6e8ce3da880995b05dd93871c8c41aaf44
   > Blocks: 0            Seconds: 0
   > contract address:    0x519d5e729fbE6B3e4607260413Fb684759612465
   > block number:        5600785
   > block timestamp:     1634259022
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4633086813877
   > gas used:            8100353 (0x7b9a01)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636271306 ETH

proxy address:0x519d5e729fbE6B3e4607260413Fb684759612465
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0002495683538 ETH
  
```

# Dev
```
3_deploy-dev-arbitrum.js
========================

   Replacing 'DevArbitrum'
   -----------------------
   > transaction hash:    0x16e437932ccb07321d589942adc8c7f0b42d8d88a0fe11f1986ed2d60621fff3
   > Blocks: 3            Seconds: 5
   > contract address:    0x60E08416Bd176a365eE66F7d035446825e14D0D5
   > block number:        5600836
   > block timestamp:     1634259202
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4628774670387
   > gas used:            16295792 (0xf8a770)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0003291749984 ETH

logic address:0x60E08416Bd176a365eE66F7d035446825e14D0D5
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x410fc128e5b2c56dec6b21c61868730a195ded826a70620a9bb052a34d5818bd
   > Blocks: 0            Seconds: 0
   > contract address:    0xc28BBE3B5ec1b06FDe258864f12c1577DaDFadDC
   > block number:        5600839
   > block timestamp:     1634259202
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4627956396566
   > gas used:            8101721 (0x7b9f59)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636547642 ETH

proxy address:0xc28BBE3B5ec1b06FDe258864f12c1577DaDFadDC
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0004928297626 ETH

```

# Dev Bridge
```
4_deploy-dev-bridge.js
======================

   Replacing 'DevBridge'
   ---------------------
   > transaction hash:    0x7f13a86f602b927307403f5f97ef500a9351e11ddc90f3f5d840a602c19c9086
   > Blocks: 0            Seconds: 0
   > contract address:    0xc6E54D77c0d1F023c3cc6613A31B9f8B3367E7f2
   > block number:        5600850
   > block timestamp:     1634259202
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4626772123591
   > gas used:            7075706 (0x6bf77a)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001429292612 ETH

logic address:0xc6E54D77c0d1F023c3cc6613A31B9f8B3367E7f2
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x2d4509caeb7375939c3057b264249c3d64d9b9369aaa62fdb933d7c5120d468f
   > Blocks: 0            Seconds: 0
   > contract address:    0xCBffAD9738B627Fb9eE3fef691518AAdB98Bc86f
   > block number:        5600853
   > block timestamp:     1634259262
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.462595385987
   > gas used:            8101621 (0x7b9ef5)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636527442 ETH

proxy address:0xCBffAD9738B627Fb9eE3fef691518AAdB98Bc86f
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0003065820054 ETH
```

# Lockup
```
5_deploy-lockup.js
==================

   Replacing 'Lockup'
   ------------------
   > transaction hash:    0x9710a318a327f1a1aae4e17a9237f8e8b5d206989613ae1c89a0117c07866617
   > Blocks: 4            Seconds: 5
   > contract address:    0xdb0eBa11EC0F8Bee3662977312ff5Ca3934De1Be
   > block number:        5600867
   > block timestamp:     1634259262
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4617137987101
   > gas used:            85230925 (0x514854d)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.001721664685 ETH

logic address:0xdb0eBa11EC0F8Bee3662977312ff5Ca3934De1Be
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xb0c3b2151a7e071566dfb392786f40e33088b66deb02b07416e56390863c77ec
   > Blocks: 0            Seconds: 0
   > contract address:    0x4944CA0423f42DF7c77ad8Cd53F30f31A097F4fa
   > block number:        5600875
   > block timestamp:     1634259292
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4616319711159
   > gas used:            8101742 (0x7b9f6e)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636551884 ETH

proxy address:0x4944CA0423f42DF7c77ad8Cd53F30f31A097F4fa
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0018853198734 ETH

```

# MarketFactory
```
6_deploy-market-factory.js
==========================

   Replacing 'MarketFactory'
   -------------------------
   > transaction hash:    0x6cc696c244d5ae7757012d9038cda5521af369233b7807dba0858ff4176d301b
   > Blocks: 8            Seconds: 9
   > contract address:    0x029bab556E095E5166a7Be02eC4C2dcE26925470
   > block number:        5600889
   > block timestamp:     1634259292
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.460794966653
   > gas used:            81024380 (0x4d4557c)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.001636692476 ETH

logic address:0x029bab556E095E5166a7Be02eC4C2dcE26925470
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x7d14a93a31b1860396a63cab7e363d36c228142ea2dd5e5e661035c7054d13e8
   > Blocks: 3            Seconds: 5
   > contract address:    0x84b6712Ec4174536daBf019fa6549A2e2125DEae
   > block number:        5600898
   > block timestamp:     1634259292
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4607131952552
   > gas used:            8096178 (0x7b89b2)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001635427956 ETH

proxy address:0x84b6712Ec4174536daBf019fa6549A2e2125DEae
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0018002352716 ETH

```

# Metrics Factory

```
7_deploy-metrics-factory.js
===========================

   Replacing 'MetricsFactory'
   --------------------------
   > transaction hash:    0x628cf275264827ec563f714d9e452e83bbffe71890f5a4615768002b12712840
   > Blocks: 0            Seconds: 0
   > contract address:    0xCF1311125dD6038aD2e993D64E120Aaf67B7DA5a
   > block number:        5600912
   > block timestamp:     1634259352
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4604275812639
   > gas used:            26218159 (0x1900eaf)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0005296068118 ETH

logic address:0xCF1311125dD6038aD2e993D64E120Aaf67B7DA5a
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x0c4585d2d86a03c7037abbc50cb65dd9f07dd5bdc2b350a16b894c5b757ce847
   > Blocks: 0            Seconds: 0
   > contract address:    0x650663aD898A018cca44Ac224Be2286D14B7421d
   > block number:        5600915
   > block timestamp:     1634259352
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4603457676582
   > gas used:            8100357 (0x7b9a05)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636272114 ETH

proxy address:0x650663aD898A018cca44Ac224Be2286D14B7421d
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0006932340232 ETH

```

# Policy Factory

```
8_deploy-policy-factory.js
==========================

   Replacing 'PolicyFactory'
   -------------------------
   > transaction hash:    0xf7bd06220afe7221959c0e85127d7d711589b09bb098f1a5c04a4c7c2ee75644
   > Blocks: 2            Seconds: 5
   > contract address:    0x78e88afb1a10E0CC372b0b9b5BC4E8392e6EE3f7
   > block number:        5600929
   > block timestamp:     1634259352
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4600834778595
   > gas used:            24108183 (0x16fdc97)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0004869852966 ETH

logic address:0x78e88afb1a10E0CC372b0b9b5BC4E8392e6EE3f7
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xb81bff8535b3f67f1f6b170ddcd8416d50d7cf3fba4d0cc21d93aa5f55a7fc6c
   > Blocks: 0            Seconds: 0
   > contract address:    0x485085f157dD7Ba451f0AB6Fa2ca42421CBA1d3c
   > block number:        5600935
   > block timestamp:     1634259412
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4600016655264
   > gas used:            8100231 (0x7b9987)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636246662 ETH

proxy address:0x485085f157dD7Ba451f0AB6Fa2ca42421CBA1d3c
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0006506099628 ETH
```

# PropertyFactory
```
9_deploy-property-factory.js
============================

   Deploying 'PropertyFactory'
   ---------------------------
   > transaction hash:    0xd264324fc825dab7ca46fd272b43c6822577e7112ba9ccc0ff9e2ca09b699870
   > Blocks: 5            Seconds: 9
   > contract address:    0x9d8D4d9224a5D612e64dd62Df5D28D375466759f
   > block number:        5600977
   > block timestamp:     1634259532
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4590648290073
   > gas used:            16861863 (0x1014aa7)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0003406096326 ETH

logic address:0x9d8D4d9224a5D612e64dd62Df5D28D375466759f
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x4d3d7cc1f4db5613477c0f7036f3bd4ccb14505a395b3e905a750b4e32b5bd97
   > Blocks: 0            Seconds: 0
   > contract address:    0x66446E01c5a2fdA8FC5Af640a12E66c078903487
   > block number:        5600982
   > block timestamp:     1634259532
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4589830434695
   > gas used:            8097578 (0x7b8f2a)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001635710756 ETH

proxy address:0x66446E01c5a2fdA8FC5Af640a12E66c078903487
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0005041807082 ETH
```

# S Tokens Manager

```
10_deploy-s-tokens-manager.js
=============================

   Deploying 'STokensManager'
   --------------------------
   > transaction hash:    0xf8f893ca6a61963a91af064ad266d3757e53c9c767b70686ccac7799fd879158
   > Blocks: 3            Seconds: 9
   > contract address:    0xAfeF452B4Be4Ab155FE0bCB616123ab8E344655f
   > block number:        5601018
   > block timestamp:     1634259652
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4578514900907
   > gas used:            110173854 (0x6911e9e)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0022255118508 ETH

logic address:0xAfeF452B4Be4Ab155FE0bCB616123ab8E344655f
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x7ee20918e124860763fb150b64a645f232058a4694031917926a47c6b08e0ccd
   > Blocks: 3            Seconds: 5
   > contract address:    0xe45d65c6d6aA3e2a4c8aAcc0C8153778663fe794
   > block number:        5601022
   > block timestamp:     1634259652
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4577696627288
   > gas used:            8101719 (0x7b9f57)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636547238 ETH

proxy address:0xe45d65c6d6aA3e2a4c8aAcc0C8153778663fe794
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0023891665746 ETH
```

# Withdraw

```
11_deploy-withdraw.js
=====================

   Replacing 'Withdraw'
   --------------------
   > transaction hash:    0x89428bc90753b8a12a93babec99c0502a33418bc197ae3ba5f0e07a416efb398
   > Blocks: 1            Seconds: 5
   > contract address:    0xA033268D5F2e3ED21596fb11bB7512096DCcb20B
   > block number:        5601033
   > block timestamp:     1634259652
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4573258411356
   > gas used:            41481076 (0x278f374)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0008379177352 ETH

logic address:0xA033268D5F2e3ED21596fb11bB7512096DCcb20B
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xb0f23a151dcc1892d90458b017b58875899e3f1184956375144da313e87e5657
   > Blocks: 0            Seconds: 0
   > contract address:    0xFBfB9aD095f906d7E354F7ee31d88F0ca517A9C0
   > block number:        5601039
   > block timestamp:     1634259712
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4572440139252
   > gas used:            8101704 (0x7b9f48)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0001636544208 ETH

proxy address:0xFBfB9aD095f906d7E354F7ee31d88F0ca517A9C0
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:      0.001001572156 ETH
```

# grant
```
taniguchieinoMacBook-Pro:protocol-l2 taniguchiakira$ npx truffle migrate --network arbitrum_testnet

Compiling your contracts...
===========================
> Compiling ./contracts/test/common/proxy/UpgradeabilityLibraryV1.sol
> Compiling ./contracts/test/common/proxy/UpgradeabilityLibraryV2.sol
> Artifacts written to /Users/taniguchiakira/frame00/protocol-l2/build/arbitrum-contracts
> Compiled successfully using:
   - solc: 0.8.9+commit.e5eed63a.Emscripten.clang



Starting migrations...
======================
> Network name:    'arbitrum_testnet'
> Network id:      421611
> Block gas limit: 53747444 (0x3341ef4)


1_grant-roll.js
===============
dev arbitrum address:0xc28BBE3B5ec1b06FDe258864f12c1577DaDFadDC
minter role:0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6
buner role:0x3c11d16cbaffd01df69ce1c404f6340ee057498f5f00246190ea54220576a848
   -------------------------------------
   > Total cost:                   0 undefined


Summary
=======
> Total deployments:   0
> Final cost:          0 undefined
```

# update MetricsFactory
```
Starting migrations...
======================
> Network name:    'arbitrum_testnet'
> Network id:      421611
> Block gas limit: 57378852 (0x36b8824)


1_update-metrics-factory.js
===========================

   Replacing 'MetricsFactory'
   --------------------------
   > transaction hash:    0x2d948429f722d6607e51968449a6e7d383406d30248dc6d22b0b39a69c098136
   > Blocks: 0            Seconds: 0
   > contract address:    0x0a1997c769F54b3F81AD80D6851ae56f5735f6b2
   > block number:        5609638
   > block timestamp:     1634281000
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4568706859183
   > gas used:            32406011 (0x1ee79fb)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0006546014222 ETH

logic address:0x0a1997c769F54b3F81AD80D6851ae56f5735f6b2
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
impl address:0x0a1997c769F54b3F81AD80D6851ae56f5735f6b2
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0006546014222 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.0006546014222 ETH
```

# update MarketFactory
```
1_update-metrics-factory.js
===========================

   Deploying 'MarketFactory'
   -------------------------
   > transaction hash:    0x68201238365e877785c568c0dbeab9489ab12912b679c352a4312c2b47b759fd
   > Blocks: 2            Seconds: 5
   > contract address:    0x9aA3dc7cAB9008711A0B6EC09632C049e2CF88bE
   > block number:        5816656
   > block timestamp:     1634788970
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4539310132483
   > gas used:            81028367 (0x4d4650f)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0016367730134 ETH

logic address:0x9aA3dc7cAB9008711A0B6EC09632C049e2CF88bE
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
impl address:0x9aA3dc7cAB9008711A0B6EC09632C049e2CF88bE
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0016367730134 ETH
```
# update DevArbitrum

```
Starting migrations...
======================
> Network name:    'arbitrum_testnet'
> Network id:      421611
> Block gas limit: 46565585 (0x2c688d1)


1_update-metrics-factory.js
===========================

   Deploying 'DevArbitrum'
   -----------------------
   > transaction hash:    0x33174735609c0b39a2d708186580adf7d254850be4f212eaf12ee088509efdab
   > Blocks: 4            Seconds: 5
   > contract address:    0xf341F5097Aa05E93cf1daFFd7B4249198A92381A
   > block number:        6190636
   > block timestamp:     1635738882
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.452816441618019568
   > gas used:            70235575 (0x42fb5b7)
   > gas price:           0.026874184 gwei
   > value sent:          0 ETH
   > total cost:          0.0018875237658958 ETH

logic address:0xf341F5097Aa05E93cf1daFFd7B4249198A92381A
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
impl address:0xf341F5097Aa05E93cf1daFFd7B4249198A92381A
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.0018875237658958 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.0018875237658958 ETH
```

# market
```
github market deployed to: 0x1CF5A65D5594C507D797c855D71cF5524B15a639
market proxy deployed to: 0x377B7d9C2DA6eD293EA62d2bCdA1cF54009751F8
```

# policy
```
1_deploy-policy.js
==================

   Deploying 'Policy1'
   -------------------
   > transaction hash:    0x21a6ebfb247cabd9ca5e2cf3c84a37ea5b5fc7c79947f4e55a268b7e9f234044
   > Blocks: 2            Seconds: 5
   > contract address:    0xf20f18502dDb81ff4265D4E7B09a754a1BbC4782
   > block number:        5701342
   > block timestamp:     1634534308
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.4558693499104
   > gas used:            18882662 (0x1202066)
   > gas price:           0.0202 gwei
   > value sent:          0 ETH
   > total cost:          0.0003814297724 ETH

policy address:0xf20f18502dDb81ff4265D4E7B09a754a1BbC4782
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
```

# Tresuary
```
logic address:0xf272da41d66400F28a868743197024E1E8eA2377
proxy address:0xB398982a2301252F0eFbfaF320f9816cD5869007
```

# YoutuebMarket
```
$ npx hardhat run scripts/deploy-youtube-market-v2.ts  --network arbitrumRinkeby
No need to generate any newer typings.
youtube market deployed to: 0xAd3d7435b43cd1cc7a469AF2ae6Da22f23419F88
market proxy deployed to: 0x9bCb3F85b0b01968F5e0100652a53958c8558452
```

# MarketFactory update
```
1_redeploy-market-factory.js
============================

   Deploying 'MarketFactory'
   -------------------------
   > transaction hash:    0xe96f09eff2f131975936df875e70d248f6f58d9452d06308d3b6090065054a9c
   > Blocks: 3            Seconds: 9
   > contract address:    0xFe44bC7D5EabD477bEB56224Ec2D73D9cFC6F9c2
   > block number:        6795634
   > block timestamp:     1637214463
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.451888715310172893
   > gas used:            90524671 (0x5654bff)
   > gas price:           0.020019676 gwei
   > value sent:          0 ETH
   > total cost:          0.001812274583426596 ETH

logic address:0xFe44bC7D5EabD477bEB56224Ec2D73D9cFC6F9c2
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76

   Deploying 'DevProxy'
   --------------------
   > transaction hash:    0x44f7d88e539b1e3267c3b54c7ce6765afd02333a0da812a8d7292d844864ce46
   > Blocks: 0            Seconds: 0
   > contract address:    0x6EA7a231dc747fBEf931639B15908625f31287bf
   > block number:        6795638
   > block timestamp:     1637214463
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.451807615145944763
   > gas used:            8102045 (0x7ba09d)
   > gas price:           0.020019676 gwei
   > value sent:          0 ETH
   > total cost:          0.00016220031583742 ETH

proxy address:0x6EA7a231dc747fBEf931639B15908625f31287bf
registry address:0x519d5e729fbE6B3e4607260413Fb684759612465
set proxy address to registry
set proxy address is 0x6EA7a231dc747fBEf931639B15908625f31287bf
[
  '0xeb85170bCE4Ea8a9ca0fb5B6620aB74Ef111a50C',
  '0x53f8A1DEe0aF272d995aF1e206116172c00f2eb4'
]
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.001974474899264016 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.001974474899264016 ETH
```

# update s token manager
```
1_update-s-token-manager.js
===========================

   Deploying 'STokensManager'
   --------------------------
   > transaction hash:    0x0b2e55fe4ea87da8064a2d31c2d353ca14fa48244e8abf8caaa5dece00eb7f41
   > Blocks: 2            Seconds: 9
   > contract address:    0x50aA1325c07f0e74bF061337e13650464CC0f0b5
   > block number:        7522568
   > block timestamp:     1639467755
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.450421500424982177
   > gas used:            128325614 (0x7a617ee)
   > gas price:           0.020561404 gwei
   > value sent:          0 ETH
   > total cost:          0.002638554793002056 ETH

logic address:0x50aA1325c07f0e74bF061337e13650464CC0f0b5
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
proxy address:0xe45d65c6d6aA3e2a4c8aAcc0C8153778663fe794
impl address:0x50aA1325c07f0e74bF061337e13650464CC0f0b5
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.002638554793002056 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.002638554793002056 ETH
```

# update property factory
```
1_update-property-factory.js
============================
admin address:0x00551f424BD3426A1B15eb1Ea4680cc2bf7E9D76
property factory proxy address:0x66446E01c5a2fdA8FC5Af640a12E66c078903487

   Deploying 'PropertyFactory'
   ---------------------------
   > transaction hash:    0xe8940c4b0df273bbce839dee1464edb5bbf2d46b9c2a7362b6e3123988a77ad3
   > Blocks: 2            Seconds: 5
   > contract address:    0xdE221cFF546eDD0469f1BED8DA07361812456861
   > block number:        9008041
   > block timestamp:     1643160788
   > account:             0xDaEca4F52C4bE0d6e7DE675C2FEB4C3006A96C84
   > balance:             0.449907053507391885
   > gas used:            36065646 (0x226516e)
   > gas price:           0.017567108 gwei
   > value sent:          0 ETH
   > total cost:          0.000633569098371768 ETH

logic address:0xdE221cFF546eDD0469f1BED8DA07361812456861
impl address:0xdE221cFF546eDD0469f1BED8DA07361812456861
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.000633569098371768 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.000633569098371768 ETH
```
```
$ npx hardhat run scripts/deploy-discord-market-v2.ts  --network arbitrumRinkebyNo need to generate any newer typings.
discord market v2 deployed to: 0xe0A3dfb1eD0DA2e201cb497ce71F283f8C0065Fa
market v2 proxy deployed to: 0x78D3dA4dAFB2c51C0Ee7e598C871ce4d73cF728e
market proxy v2 khaosRole is attached to: 0x913404b5d02E9F685D793f23FD8774312668CE1B
```