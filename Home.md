# What is this?

This app covers the most basic and essential functionality of the Polymath protocol, and that is **Security Token creation**. Creating a token requires two interactions with Polymath `SecurityTokenRegistry` contract, while paying required fees in `POLY`.
1. First, reserve your preferred symbol.
2. Second and last step is to configure and deploy the security token.
As [usual](https://github.com/PolymathNetwork/whitelist-standalone/wiki/1.-Using-Polymath-SDK-to-connect-to-smart-contracts), we are using [Polymath SDK](https://github.com/PolymathNetwork/polymath-sdk/) which abstracts those operations for us. hence, no special knowledge of the `SecurityTokenRegistry` contract is required, though it certainly won't harm.

# Prerequisites

To make our lives easier, we are going to bootstrap this app using the [dapp-boilerplate](https://github.com/PolymathNetwork/dapp-boilerplate) template. Make sure to create a new repo using that template. Also, feel free to check out how it was built by reading [this guide](https://github.com/PolymathNetwork/dapp-boilerplate/wiki).

# Resources

- [Polymath SDK getting started guide](https://github.com/PolymathNetwork/polymath-sdk/blob/master/docs/getting_started.rst).
- [SecurityTokenRegistry contract](https://developers.polymath.network/docs/1.3.0/SecurityTokenRegistry.html). 