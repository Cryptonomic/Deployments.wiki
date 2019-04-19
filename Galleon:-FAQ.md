## Frequently asked questions

[Why do I see a security notice when I interact with smart contracts?](#smart-contracts)

[Why do I get 'The provided string doesn't look like hex data' error when I am importing my fundraiser account](#import-fundraiser-hex)

[Why are my transactions failing?](#failing-transactions)

[Can I use my Trezor with Galleon](#trezor)

[I am using Ledger with some other wallet. How can I switch to Galleon?](#galleon-switch)

## Their answers

## <a name="smart-contracts">Security Notice with Smart Contracts</a>

Galleon is not yet capable of locally forging smart contract operations. Due to this incapability, every time you try to interact with a smart contract, the Tezos Node you are connected to will forge the operation on your behalf. Although this sounds fine, it puts some amount of trust between you and the Tezos Node. If the Tezos Node you are using is compromised or malicious, it might end up forging a fake transaction without you noticing.

Galleon is capable of locally verifying operations such as sending a transaction, originating a delegated address or changing the baker of a delegated address and not allowing you to complete them if something seems off. We are working hard on adding the same verification methods to smart contract interactions and hoping to release it with our upcoming version.

## <a name="import-fundraiser-hex">'The provided string doesn't look like hex data'</a>

'The provided string doesn't look like hex data' error during importing a fundraiser account shows that a value entered is incorrect.

We have noticed that some users make a mistake while entering the 15-word seed. Every word should be inputted with a single space in between and no spaces at the end.

i.e; bag analyst system pulse transfer chase gift giraffe neither valley skull either develop salute bid

Please make sure that you don't have a space after the last word. So it should be 'bid' not 'bid '

Leaving a space after any entry is a common mistake. Please double check that you don't have a space after your key hash, e-mail address or activation code.

If you are certain that you have entered your 15-word seed, public key hash, e-mail address and activation code correctly, the only option remaining for an error is your password. Please make sure that you are using the password which you have used when generating the Tezos paper wallet to participate in the Fundraiser back in summer 2017.

## <a name="failing-transactions">Failing Transactions</a>

Most probably you are using an older version of Galleon, which does not support the most recent version of the Tezos protocol. Please upgrade your wallet to the [most recent version](https://github.com/Cryptonomic/Deployments/wiki/Galleon:-Releases) and try sending the same transaction again.

## <a name="trezor">Trezor with Galleon</a>

Galleon does not yet offer support for Trezor. Although it is our roadmap, we do not have an estimated time of release for this feature. At the meantime, we suggest you take a look at [TezBox](https://tezbox.com/) or [SimpleStaking](https://simplestaking.com/) for Trezor support.

## <a name="galleon-switch">Switching to Galleon with Ledger</a>

If you are using a Ledger Nano S device with another wallet provider and want to switch to Galleon, please follow below steps:

1 - Download the latest version of [Galleon](https://github.com/Cryptonomic/Deployments/wiki/Galleon:-Releases)

2 - Connect your Ledger to your computer, unlock it and go into the Tezos Wallet App

3 - Launch Galleon

4 - Go to settings, scroll down to Hardware Wallet Settings and select the derivation path you used with your other wallet provider.

5 - Go back to login page

6 - Click on Connect with Ledger, and confirm your Ledger to share your public key.