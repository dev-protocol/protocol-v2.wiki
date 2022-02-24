# Link
## Admin
[logic](https://arbiscan.io/address/0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62)

## MarketFactory
[proxy](https://arbiscan.io/address/0xaF490bA3EaFf9495f01407EC22027bD90eaFABb1)

## PropertyFactory
[proxy](https://arbiscan.io/address/0xa4C8A1E3012E8fBE21f2936DEab6dD50A0A05774)

## GitHab Market
[market](https://arbiscan.io/address/0x84b9e407e2Ee76A641b45d007bBFd9e60a13FF7d)<br>
[behavior proxy](https://arbiscan.io/address/0xE642B3a60F6Ef0e6dACF2388725eb487059E7739)

## YoutubeMarket
[market](https://arbiscan.io/address/0x61999A2F3f403957315255D08A969602f19F2Dcf)<br>
[behavior proxy](https://arbiscan.io/address/0x26f3DC14C3B87925cb518c55D9D8968B24Be0FE4)<br>

## DiscordMarket
[market](https://arbiscan.io/address/0x0f02e7c1bc8769B56B20E03d2Fe277b42194C260)<br>
[behavior proxy](https://arbiscan.io/address/0xFAd92AB19dcde96d63ae720eB0DFF2dd485C65AC)<br>

# log

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57351234 (0x36b1c42)


1_deploy-admin.js
=================

   Deploying 'DevAdmin'
   --------------------
   > transaction hash:    0x2321e1c96eb69a4b1d6146ba0692a77b6e136df722e1bfb5ccfde419b2a6d231
   > Blocks: 0            Seconds: 0
   > contract address:    0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62
   > block number:        2754891
   > block timestamp:     1635745087
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.97788346630683073
   > gas used:            15953439 (0xf36e1f)
   > gas price:           2.8 gwei
   > value sent:          0 ETH
   > total cost:          0.0446696292 ETH

admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0446696292 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.0446696292 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57563518 (0x36e597e)


2_deploy-address-registry.js
============================

   Deploying 'AddressRegistry'
   ---------------------------
   > transaction hash:    0x44a6293bcc49aaa671e4a4a76d6fd61b5d4e5644b9e1b00b60dbb629627dfd29
   > Blocks: 0            Seconds: 0
   > contract address:    0x0a15Ccf5E6029AaAeBc5F01b09d3C240Dc56c5f9
   > block number:        2754941
   > block timestamp:     1635745239
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.954472321954521778
   > gas used:            16887396 (0x101ae64)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0236423544 ETH

logic address:0x0a15Ccf5E6029AaAeBc5F01b09d3C240Dc56c5f9
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Deploying 'DevProxy'
   --------------------
   > transaction hash:    0x5af552be1550facfbf765d1717935155846cb38da66200f151eb7fec9b2c6cc8
   > Blocks: 0            Seconds: 0
   > contract address:    0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
   > block number:        2754944
   > block timestamp:     1635745239
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.924619224169379227
   > gas used:            21534235 (0x148961b)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.030147929 ETH

proxy address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0537902834 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.0537902834 ETH
```
```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57420406 (0x36c2a76)


3_deploy-dev-arbitrum.js
========================

   Deploying 'DevArbitrum'
   -----------------------
   > transaction hash:    0x9be2a81dc66ac9fe0fe0986eb7f53feeb2f17cbe72fc6cd5a2c2105a75b65b08
   > Blocks: 2            Seconds: 5
   > contract address:    0x56ff6F36287aB1D9A8FFCb498e96fF1051B4Fa0E
   > block number:        2754988
   > block timestamp:     1635745381
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.825803828908182637
   > gas used:            70229055 (0x42f9c3f)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.098320677 ETH

logic address:0x56ff6F36287aB1D9A8FFCb498e96fF1051B4Fa0E
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x88d34e4e7161089ebb2f3434a2a97266741efedca19a47828365ae951d8991a7
   > Blocks: 0            Seconds: 0
   > contract address:    0x91F5dC90979b058eBA3be6B7B7e523df7e84e137
   > block number:        2754993
   > block timestamp:     1635745381
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.814576738411148971
   > gas used:            8098550 (0x7b92f6)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.01133797 ETH

proxy address:0x91F5dC90979b058eBA3be6B7B7e523df7e84e137
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:         0.109658647 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.109658647 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57559086 (0x36e482e)


4_deploy-dev-bridge.js
======================

   Deploying 'DevBridge'
   ---------------------
   > transaction hash:    0x198330dbb4668b17156993bb2203bc88be0255c1bbe9c5644187bb73cf37b525
   > Blocks: 0            Seconds: 0
   > contract address:    0x926D9cb13bAb3482836566c423cFE6a3Bc910330
   > block number:        2755102
   > block timestamp:     1635745741
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.766910401186980409
   > gas used:            29538928 (0x1c2ba70)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0413544992 ETH

logic address:0x926D9cb13bAb3482836566c423cFE6a3Bc910330
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x5d66fc0ed020deb7a6fa02526374b8b765f5dcd142b898cf764b18f2b4056cde
   > Blocks: 0            Seconds: 0
   > contract address:    0x4B1dbc880574D36772E5e138C0ed7718Fe323BD2
   > block number:        2755106
   > block timestamp:     1635745741
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.755681425310085355
   > gas used:            8099910 (0x7b9846)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.011339874 ETH

proxy address:0x4B1dbc880574D36772E5e138C0ed7718Fe323BD2
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0526943732 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.0526943732 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57023709 (0x3661cdd)


5_deploy-lockup.js
==================

   Deploying 'Lockup'
   ------------------
   > transaction hash:    0x910c1ad3740e69ace3edc2fa04e84e524e88ed97cc31b3b7358145fc7cbd201b
   > Blocks: 2            Seconds: 5
   > contract address:    0xe7a21C310c2344ffF2272e5000533BE76Cd0c52a
   > block number:        2755148
   > block timestamp:     1635745834
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.634692964743980341
   > gas used:            85226761 (0x5147509)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.1193174654 ETH

logic address:0xe7a21C310c2344ffF2272e5000533BE76Cd0c52a
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x82b18de76731f1d92fdccdc8e1a766b97bc09d97d8f9e124f779b5042dcfff8f
   > Blocks: 0            Seconds: 0
   > contract address:    0x1A2B49e10013C40AAC9b6f9e785837bfd329e5e0
   > block number:        2755152
   > block timestamp:     1635745857
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.623465861770168186
   > gas used:            8098559 (0x7b92ff)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113379826 ETH

proxy address:0x1A2B49e10013C40AAC9b6f9e785837bfd329e5e0
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:         0.130655448 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.130655448 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57499247 (0x36d5e6f)


6_deploy-market-factory.js
==========================

   Deploying 'MarketFactory'
   -------------------------
   > transaction hash:    0x359142e53073121e5b645b98356a1856f5f3fa794d624f67d1173ca0c2d8f04a
   > Blocks: 2            Seconds: 9
   > contract address:    0x7E026eA54F20E08D0149F4B16aa091297f09D96F
   > block number:        2755175
   > block timestamp:     1635745901
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.508588638213373264
   > gas used:            81024681 (0x4d456a9)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.1134345534 ETH

logic address:0x7E026eA54F20E08D0149F4B16aa091297f09D96F
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xf67755e1527a60c0ba0eea1bcec0dc9dcd4665da2b2552ea00bb40c7f1fe3520
   > Blocks: 0            Seconds: 0
   > contract address:    0xa2d49EF868b3F8C9501fF9bC836f0679A45E121c
   > block number:        2755177
   > block timestamp:     1635745901
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.497359762150706122
   > gas used:            8099838 (0x7b97fe)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113397732 ETH

proxy address:0xa2d49EF868b3F8C9501fF9bC836f0679A45E121c
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.1247743266 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.1247743266 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57234472 (0x3695428)


7_deploy-metrics-factory.js
===========================

   Deploying 'MetricsFactory'
   --------------------------
   > transaction hash:    0xa523db6983bf43224b214f1f90cee98bcc699350c75a3cfdd0f9b9597f4e909b
   > Blocks: 1            Seconds: 5
   > contract address:    0x45823863D452eb1e57D9b5E79BAa0aa6D62A2cfD
   > block number:        2755195
   > block timestamp:     1635745991
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.449589630605889025
   > gas used:            32404555 (0x1ee744b)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.045366377 ETH

logic address:0x45823863D452eb1e57D9b5E79BAa0aa6D62A2cfD
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x39ff5c32197ca9b49a89c9ee4323ef56ab55dd0d79cbffd6dd9d1c98f6a05e90
   > Blocks: 0            Seconds: 0
   > contract address:    0xEdCF7765B7Be6415D02173e4645604bB1A377929
   > block number:        2755197
   > block timestamp:     1635745991
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.438360532733826523
   > gas used:            8099998 (0x7b989e)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113399972 ETH

proxy address:0xEdCF7765B7Be6415D02173e4645604bB1A377929
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0567063742 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.0567063742 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57384665 (0x36b9ed9)


8_deploy-policy-factory.js
==========================

   Deploying 'PolicyFactory'
   -------------------------
   > transaction hash:    0xd76b20d88d228a31f42313f45863ff24360a92d440b2dbf95476d5193cebffc4
   > Blocks: 0            Seconds: 0
   > contract address:    0xf8BD1e514dd2F74e6319F9CB237A4EeE67682d8a
   > block number:        2755254
   > block timestamp:     1635746156
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.402376211527474447
   > gas used:            24105035 (0x16fd04b)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.033747049 ETH

logic address:0xf8BD1e514dd2F74e6319F9CB237A4EeE67682d8a
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x0a39edad0c59dc04f6fdf1f4e23c94c4cf4048b452f85309087b78252774fab0
   > Blocks: 0            Seconds: 0
   > contract address:    0x2ef61A14284A0f45813e492b3696F4BD2cc51B6f
   > block number:        2755256
   > block timestamp:     1635746156
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.391149115485205897
   > gas used:            8098554 (0x7b92fa)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113379756 ETH

proxy address:0x2ef61A14284A0f45813e492b3696F4BD2cc51B6f
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0450850246 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.0450850246 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57525786 (0x36dc61a)


9_deploy-property-factory.js
============================

   Deploying 'PropertyFactory'
   ---------------------------
   > transaction hash:    0xec523139ed60fd129cc44abb6352ec6a56045b1abe7f7b3694c2c61423cb2743
   > Blocks: 1            Seconds: 5
   > contract address:    0x09387230Ec62635780825B15c57973CFB5C97100
   > block number:        2755275
   > block timestamp:     1635746235
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.277002626345793535
   > gas used:            80284455 (0x4c90b27)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.112398237 ETH

logic address:0x09387230Ec62635780825B15c57973CFB5C97100
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xd4bfcb41b4d7e5458edd35db301ae83c1f7e707570e40e81339cc795f1be95d0
   > Blocks: 0            Seconds: 0
   > contract address:    0xa4C8A1E3012E8fBE21f2936DEab6dD50A0A05774
   > block number:        2755277
   > block timestamp:     1635746235
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.265775602391578477
   > gas used:            8098502 (0x7b92c6)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113379028 ETH

proxy address:0xa4C8A1E3012E8fBE21f2936DEab6dD50A0A05774
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.1237361398 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.1237361398 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57592073 (0x36ec909)


10_deploy-s-tokens-manager.js
=============================

   Deploying 'STokensManager'
   --------------------------
   > transaction hash:    0xd9300c2700b29941020a97a6255bd6fd96ed140345e610b00536afa1e0e31d65
   > Blocks: 1            Seconds: 5
   > contract address:    0x7FD7931007FF28c3c5e53884Dd807c815C190674
   > block number:        2755316
   > block timestamp:     1635746356
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.110473450169259115
   > gas used:            110171026 (0x6911392)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.1542394364 ETH

logic address:0x7FD7931007FF28c3c5e53884Dd807c815C190674
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0x11e68ab17e32edbf011a9f8e95de61b582a5abcdc2429e78de825a34e29c6b0c
   > Blocks: 0            Seconds: 0
   > contract address:    0x40d999931f7055F670511860e24624939e71a96a
   > block number:        2755321
   > block timestamp:     1635746367
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.09924844329423394
   > gas used:            8097047 (0x7b8d17)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113358658 ETH

proxy address:0x40d999931f7055F670511860e24624939e71a96a
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.1655753022 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.1655753022 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57523157 (0x36dbbd5)


11_deploy-withdraw.js
=====================

   Deploying 'Withdraw'
   --------------------
   > transaction hash:    0x9b215a1196e71ca979ecc7280e4cb7f170cd61711620fffe254678dd9a6634c0
   > Blocks: 2            Seconds: 5
   > contract address:    0x6262627Ea076358551A5D254Eb8385a0d137ceA0
   > block number:        2755380
   > block timestamp:     1635746565
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.038777331095060101
   > gas used:            41166496 (0x27426a0)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0576330944 ETH

logic address:0x6262627Ea076358551A5D254Eb8385a0d137ceA0
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Replacing 'DevProxy'
   --------------------
   > transaction hash:    0xf8f2b3d81321cf4de6d74a8a2520b0d8b51eb87e4e7b45d833a200665ea84014
   > Blocks: 0            Seconds: 0
   > contract address:    0x1c2699e43F0Bc47b45F27BFc84e99c64851A4BF0
   > block number:        2755381
   > block timestamp:     1635746565
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             3.02754840096635284
   > gas used:            8099877 (0x7b9825)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0113398278 ETH

proxy address:0x1c2699e43F0Bc47b45F27BFc84e99c64851A4BF0
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
finished to initialize
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0689729222 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.0689729222 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57582024 (0x36ea1c8)


1_set-cap-setter-address-role.js
================================
registry proxy address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
cap setter address:0x0000000000000000000000000000000000000000
cap setter address:0xc9f64eC1AADdD00ddf68fcDe85397d5C29197C95
   -------------------------------------
   > Total cost:                   0 undefined


Summary
=======
> Total deployments:   0
> Final cost:          0 undefined
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 56846232 (0x3636798)


1_deploy-policy.js
==================

   Deploying 'Policy1'
   -------------------
   > transaction hash:    0xf9d53f48546091e39d1722970bd8227556184516b0a48b8aad3cabb003a4c289
   > Blocks: 0            Seconds: 0
   > contract address:    0xe4bAca8dF8aF3bbB324BF7bB2BCd67AeF43B28fb
   > block number:        2755535
   > block timestamp:     1635747018
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             2.996126499394143196
   > gas used:            19868311 (0x12f2a97)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0278156354 ETH

policy address:0xe4bAca8dF8aF3bbB324BF7bB2BCd67AeF43B28fb
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0278156354 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.0278156354 ETH

Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57528542 (0x36dd0de)


2_apply-policy.js
=================
registry address:0x2ef61A14284A0f45813e492b3696F4BD2cc51B6f
   -------------------------------------
   > Total cost:                   0 undefined


Summary
=======
> Total deployments:   0
> Final cost:          0 undefined
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 55905147 (0x3550b7b)


1_grant-roll.js
===============
dev arbitrum address:0x91F5dC90979b058eBA3be6B7B7e523df7e84e137
minter role:0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6
buner role:0x3c11d16cbaffd01df69ce1c404f6340ee057498f5f00246190ea54220576a848
   -------------------------------------
   > Total cost:                   0 undefined


Summary
=======
> Total deployments:   0
> Final cost:          0 undefined
```

```
github market deployed to: 0x464c0Abb33536cce871c63484c28e2630A889232
market proxy deployed to: 0xE642B3a60F6Ef0e6dACF2388725eb487059E7739
```

```
market behavior address:0xE642B3a60F6Ef0e6dACF2388725eb487059E7739
khaos role:0x444c7f054ec2957114a8613d64ee9711a6b32ee2f08f102fcabfd7a79484c411
result: true
```

```
Created GitHub Market: 0x84b9e407e2Ee76A641b45d007bBFd9e60a13FF7d
```

```
Compilation finished successfully
logic address:0x2445C5a8939d3563A29E8E5E8dc11f2BF02Ea374
proxy address:0x63edE585791FaCBA27d220901f08A55Df8002FE8
```


```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57284876 (0x36a190c)


1_redeploy-market-factory.js
============================

   Deploying 'MarketFactory'
   -------------------------
   > transaction hash:    0x0016a523edffc1f66175fadb197da0be21a6d288f3de79524afb52612e30ad27
   > Blocks: 2            Seconds: 5
   > contract address:    0xEdC0BEe23d2e6642957fB3Ea8C2ce87537BA39A1
   > block number:        3446476
   > block timestamp:     1638234920
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             2.297656109096520941
   > gas used:            90519519 (0x56537df)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.1267273266 ETH

logic address:0xEdC0BEe23d2e6642957fB3Ea8C2ce87537BA39A1
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62

   Deploying 'DevProxy'
   --------------------
   > transaction hash:    0x5781417a57557b0fbd5296999b890c8a71b1bb1748204f7e4c52a36efb24411c
   > Blocks: 0            Seconds: 0
   > contract address:    0xaF490bA3EaFf9495f01407EC22027bD90eaFABb1
   > block number:        3446484
   > block timestamp:     1638234920
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             2.273488526709016841
   > gas used:            21534113 (0x14895a1)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0301477582 ETH

proxy address:0xaF490bA3EaFf9495f01407EC22027bD90eaFABb1
registry address:0xbeF4DeEA3AE863739Bd402E025c749536f491ffa
set proxy address to registry
set proxy address is 0xaF490bA3EaFf9495f01407EC22027bD90eaFABb1
[ '0x84b9e407e2Ee76A641b45d007bBFd9e60a13FF7d' ]
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.1568750848 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.1568750848 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 57371637 (0x36b6bf5)


1_update-s-token-manager.js
===========================

   Deploying 'STokensManager'
   --------------------------
   > transaction hash:    0x19a665c0d34541e2192009581d899761e808ffd6d135e2f2a6863d320cda7c3e
   > Blocks: 2            Seconds: 13
   > contract address:    0xac1699E45a39FFABF3Cb0C3977bAd35765eEcF9d
   > block number:        4103536
   > block timestamp:     1640568466
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             2.195229577458778675
   > gas used:            121033887 (0x736d49f)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.1694474418 ETH

logic address:0xac1699E45a39FFABF3Cb0C3977bAd35765eEcF9d
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62
proxy address:0x40d999931f7055F670511860e24624939e71a96a
impl address:0xac1699E45a39FFABF3Cb0C3977bAd35765eEcF9d
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.1694474418 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.1694474418 ETH
```

```
Starting migrations...
======================
> Network name:    'arbitrum_mainnet'
> Network id:      42161
> Block gas limit: 199914720 (0xbea74e0)


1_update-property-factory.js
============================
admin address:0xa3de020256816b3E2C18Fdc3e849Eed4c5e93C62
property factory proxy address:0xa4C8A1E3012E8fBE21f2936DEab6dD50A0A05774

   Deploying 'PropertyFactory'
   ---------------------------
   > transaction hash:    0x89315c3bc57bdf19efdc55fd89fd777fb284e013a98651c450359b28670d8d8e
   > Blocks: 0            Seconds: 5
   > contract address:    0x509B21245e3bECe664C79Fde7Aad36d82442B7c2
   > block number:        5158000
   > block timestamp:     1643343944
   > account:             0x1dCb85efEa6A3FB528d19B9174E88ee35BfF540a
   > balance:             2.145479552831387521
   > gas used:            36059253 (0x2263875)
   > gas price:           1.4 gwei
   > value sent:          0 ETH
   > total cost:          0.0504829542 ETH

logic address:0x509B21245e3bECe664C79Fde7Aad36d82442B7c2
impl address:0x509B21245e3bECe664C79Fde7Aad36d82442B7c2
   > Saving artifacts
   -------------------------------------
   > Total cost:        0.0504829542 ETH


Summary
=======
> Total deployments:   1
> Final cost:          0.0504829542 ETH
```
```
youtube market v2 deployed to: 0x07e9c29b20bDc526aC7C53a17787EEC086fd30c5
market v2 proxy deployed to: 0x26f3DC14C3B87925cb518c55D9D8968B24Be0FE4
market proxy v2 khaosRole is attached to: 0xc9f64eC1AADdD00ddf68fcDe85397d5C29197C95
```
```
discord market v2 deployed to: 0xCb817c0B688ae7eD95D6688fe6a7B0E2e76a7c8F
market v2 proxy deployed to: 0xFAd92AB19dcde96d63ae720eB0DFF2dd485C65AC
market proxy v2 khaosRole is attached to: 0xc9f64eC1AADdD00ddf68fcDe85397d5C29197C95
```