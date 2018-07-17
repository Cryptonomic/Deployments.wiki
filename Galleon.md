## Downloads

### Version 0.1.0b (July 17, 2018)

Galleon for the Tezos `betanet`

- [Windows](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-prod%20Setup%200.1.0-b.exe)
- [MacOS](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-prod-0.1.0-b.dmg)
- [Linux (deb)](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-prod_0.1.0-b_amd64.deb)


Galleon-test for the Tezos `zeronet`

- [Windows](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-test%20Setup%200.1.0-b.exe)
- [MacOS](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-test-0.1.0-b.dmg)
- [Linux (deb)](https://cryptonomic-wallet.nyc3.digitaloceanspaces.com/release_0.1.0b/galleon-test_0.1.0-b_amd64.deb)

MD5 hashes and signed builds coming soon!

## Tutorial Videos

[Creating and loading wallets](https://youtu.be/XWDy06FqKIg)

[Importing a fundraiser wallet](https://youtu.be/eD-y1cEwB94)

[Creating a brand new account](https://youtu.be/lLqCQUDaI1o)

[Delegating Tez](https://youtu.be/C6-lEA3HAec)

## Frequently asked questions
_We will try to fix the issues caused by us in our upcoming releases. Thank you for your patience._

---
**Question:** I am stuck at Preparing your account screen.

**Quick Fix:** Please log out and log back in to your wallet.

**Answer:** We have realized that some of the 'Public Key Reveal' operations sent from our back-end gets lost on the way. When you log out and log back in, Galleon will broadcast another 'Public Key Reveal' operation and it should fix the problem.

---
**Question:** I am stuck at Add a Delegate process.

**Quick Fix:** Make sure that your Manager account has more than 0.257 tz.

**Answer:** Delegate account origination burns a fixed gas of 0.257 tz. When the Manager Account has less than 0.257 tz, or when you try to delegate all of your tez in your Manager Account the operation gets stuck. Please make sure that you allocate 0.257 tz for the burn.

---
**Question:** I am unable to send all Manager Account funds to another address.

**Quick Fix:** Make sure that you leave 0.000001 tz in your Manager Account

**Answer:** We have realized that the network does not allow to completely empty out your Manager Account. Make sure to leave 0.000001 tz in your Manager Account.


