# Record of Trust

This repository publishes the TELOS AI Labs root signing key: [ROOT-KEY.md](ROOT-KEY.md).

The public Record, with its offline checker, is at <https://telos-labs.ai/record>.

## Check the key

1. Compute the fingerprint of the public key in ROOT-KEY.md. You need Python 3 and nothing else:

   ```bash
   python3 -c "import hashlib; print('sha256:' + hashlib.sha256(bytes.fromhex('66eadfbaabea308bf0ea5d809b024c76a7c950985677653b001e3444ed16d6ad')).hexdigest())"
   ```

   On Windows, use `py` in place of `python3`.

   It prints:

   ```text
   sha256:d7fa85af712439c614fb25cdac293b783c0c0240ac79efb57f659c0f60bea8bb
   ```

2. Check that the key in the command is the one in ROOT-KEY.md. Then compare the fingerprint with the Key ID there and with the root key fingerprint on <https://telos-labs.ai/record>. The three fingerprints must be the same.

TELOS AI Labs publishes both places, so a match shows that they agree with each other. To check the key without relying on either one, ask us for the fingerprint another way.

## License

[Apache License 2.0](LICENSE)
