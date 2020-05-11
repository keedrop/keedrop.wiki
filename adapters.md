# Adapters

**[experimental]**

Would allow to store secrets on 3rd party servers. Since no PII is stored remotely, this can be any key/value store really.

However since most of the ones below require some form of authentication, mostly via API key, this is not a viable client side solution, as it would have to expose the credentials to the client.

* [jsonbin.io](https://github.com/milgner/keedrop/wiki/jsonbin.io-adapter)
* [pastebin](https://github.com/milgner/keedrop/wiki/pastebin-adapter)