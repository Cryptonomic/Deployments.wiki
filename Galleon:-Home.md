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
_We will try to fix the issues caused by our wallet in our upcoming releases. Thank you for your patience._

---
**Question:** 
Getting stuck while trying to delegate

**Answer:** 
Most of the time this happens when you try to delegate all your funds in your Manager Account.

Please note that;

1 - The network does not allow you to completely empty out your Manager Account. You should leave at least 0.000001 tz in your Manager Account

2 - Adding a delegate burns 0.257 tz

And unfortunately, our wallet is not checking these in its current release. We will release a fix for this issue in our second release.

So for now, please try adding a delegate with;
MANAGER_BALANCE - FEE - 0.257 - 0.000001 tz

i.e; if you have 5 tz in your Manager Account and want to delegate all, try delegating;

5 - 0 (assuming low fee is 0) - 0.257 - 0.000001 = 4.742999 tz

---
**Question:** 
I'm getting the error 'The provided string doesn't look like hex data' when importing my fundraiser account

**Answer:** 
'The provided string doesn't look like hex data' error during importing a fundraiser account shows that a value entered is incorrect.

We have noticed that some users make a mistake while entering the 15-word seed. Every word should be inputted with a single space in between and no spaces at the end.

i.e; bag analyst system pulse transfer chase gift giraffe neither valley skull either develop salute bid

Please make sure that you don't have a space after the last word. So it should be 'bid' not 'bid '

Leaving a space after any entry is a common mistake. Please double check that you don't have a space after your key hash, e-mail address or activation code.

If you are certain that you have entered your 15-word seed, public key hash, e-mail address and activation code correctly, the only option remaining for an error is your password. Please make sure that you are using the password which you have used when generating the Tezos paper wallet to participate in the Fundraiser back in summer 2017.


---
**Question:** 
I am stuck at Preparing your account screen.

**Quick Fix:** 
Please log out and log back in to your wallet.

**Answer:** 
We have realized that some of the 'Public Key Reveal' operations sent from our back-end gets lost on the way. When you log out and log back in, Galleon will broadcast another 'Public Key Reveal' operation and it should fix the problem.

---
**Question:** 
I am stuck at Add a Delegate process.

**Quick Fix:** 
Make sure that your Manager account has more than 0.257 tz.

**Answer:** 
Delegate account origination burns a fixed gas of 0.257 tz. When the Manager Account has less than 0.257 tz, or when you try to delegate all of your tez in your Manager Account the operation gets stuck. Please make sure that you allocate 0.257 tz for the burn.

---
**Question:** 
I am unable to send all Manager Account funds to another address.

**Quick Fix:** 
Make sure that you leave 0.000001 tz in your Manager Account

**Answer:** 
We have realized that the network does not allow to completely empty out your Manager Account. Make sure to leave 0.000001 tz in your Manager Account.


