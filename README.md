# Record of Trust

This repository publishes the TELOS AI Labs root signing key: [ROOT-KEY.md](ROOT-KEY.md).

The public Record, with its offline checker, is at <https://telos-labs.ai/record>.

## Check the key

1. Compute the fingerprint of the public key in ROOT-KEY.md. You need Python 3 and nothing else:

   ```bash
   python3 -c "import hashlib; print('sha256:' + hashlib.sha256(bytes.fromhex('66eadfbaabea308bf0ea5d809b024c76a7c950985677653b001e3444ed16d6ad')).hexdigest())"
   ```

   It prints:

   ```text
   sha256:d7fa85af712439c614fb25cdac293b783c0c0240ac79efb57f659c0f60bea8bb
   ```

2. Compare it with the Key ID in ROOT-KEY.md and with the root key fingerprint on <https://telos-labs.ai/record>. All three must be the same.

TELOS AI Labs publishes both places. For a check that does not depend on them, get the fingerprint from us another way.

## License

[Apache License 2.0](LICENSE)
