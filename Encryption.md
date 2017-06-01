Encryption
==========

> based on the work of [@xfix](https://github.com/xfix) (see [#227](https://github.com/chaosbot/Chaos/pull/227) and [#321](https://github.com/chaosbot/Chaos/pull/321))

![Encryption mechanics](https://camo.githubusercontent.com/b36d9f3770e6244dc42bea0ce19c7114f6ae9a07/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f662f66392f5075626c69635f6b65795f656e6372797074696f6e2e737667)

The public key is uploaded on web server, and is accessible by everyone. Private key on the other hand is only on bot's side, and only chaos can decrypt messages encrypted with it. Essentially, it's to keep API keys secret, as they cannot be trusted to not be used to take over an account in a public repository.

Public key is available here: http://chaosthebot.com/pubkey.txt

## Example

```python
from encryption import decrypt
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives.serialization import load_pem_public_key
pkey = load_pem_public_key(open("server/pubkey.txt", "rb").read(), default_backend())
message = b"Hello, world!"
encrypted = pkey.encrypt(message, padding.OAEP(
   padding.MGF1(hashes.SHA1()),
   hashes.SHA1(),
   None
))
print(decrypt(encrypted))  # b'Hello, world!'
```
