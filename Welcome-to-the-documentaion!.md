# ![I was told there was documentation meme](http://www.radicalcompliance.com/wp-content/uploads/2018/08/meme-documentation-300x234.jpg)

## How do I install this?
If you don't already have golang installed, install it from [here](https://golang.org/doc/install).

If you have it you are ready to go.
Simply type `go get -u github.com/noah1510/signalprotocol` into your terminal.
That's all there is to it ;P

## What can this library do?

At the moment the followng features are included:
* X25519 Keyexchange
* X3DH using X25519 (Extended Triple Diffie-Hellman) (work in progress)

Features to follow:
* Double Ratchet Algorithm
* X3DH using X448
* (if needed) X448 Keyexchange

## Something does not work what do I do?

First search if other people had the same or a similar problem and try suggested solutions.

If this does not help you can run `go test github.com/noah1510/signalprotocol/*` to test if there is any issue with the library on your device.
In case there is a failing test please open an issue and share the test result there.
I will try to fix it ASAP (could still take a while though).

If there is no problem with the library itself try asking on Stackoverflow or something like it.

## So how does this thing work?

To keep the doc up to date I only document the code directly so I'm afraid you have to go there for now.

Soon available:
For the most up to date documentation look [here](https://godoc.org/github.com/noah1510/signalprotocol).

