# Farm Network: blockchain

![Hyperledger](https://img.shields.io/badge/Hyperledger-2F3134?logo=hyperledger&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=white)

Farmers raise money by selling shares of a crop before it is harvested. Every crop, share and payment is recorded on a permissioned blockchain, so buyer and seller see the same history.

This repo is the network itself. The web app is in [farm-network-web](https://github.com/mr-bhuvaneswaran/farm-network-web).

## How a trade works

```mermaid
sequenceDiagram
  participant I as Investor
  participant N as Network
  participant F as Farmer
  F->>N: List a crop with quantity and harvest date
  I->>N: Ask for a share
  F->>N: Accept the request
  N->>N: Check the stock and the balance
  N->>I: Create the share, take the payment
  N->>F: Add the payment, reduce the stock
  F->>N: Mark the crop as ready
```

If the stock or the investor's balance is too low, the transaction fails and nothing changes.

## What is in it

| Path, under `fabric-server/farm-network` | What it holds |
|---|---|
| `models/org.farm.network.cto` | The data model: users, commodities, crops, shares, requests and messages |
| `lib/logic.js` | The three transactions: trade a commodity, mark a crop ready, pass a share on |
| `permissions.acl` | Who may read and change what |

The other files in `fabric-server` are Hyperledger's own scripts for running Fabric on one machine. The keys and certificates in there are its public samples for development.

## Run it

Written in 2019 for Ubuntu with Hyperledger Composer 0.20, which its maintainers have since retired. `prereqs-ubuntu.sh` installs what it needed, and `fabric-server/startFabric.sh` starts the local network.

## What I would do differently today

- Write it as Fabric chaincode, since Composer is no longer maintained.
- Leave passwords out of the ledger and use Fabric's own identities.
- Replace the generated sample tests with tests for the three transactions.
