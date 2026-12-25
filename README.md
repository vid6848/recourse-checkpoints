# Recourse checkpoints

Signed checkpoints of the Recourse audit log. Each file is named after the number of log entries it covers, and holds the log's ID, that number, a root hash and a signature. `log.pub` is the public key. There is no personal data here.

To check an evidence file, pass the verifier the key and a checkpoint saved before the case opened:

```bash
./check -key log.pub -since 6985.json evidence.json
```

If the log was rewritten after that checkpoint, the verifier rejects the file. Keep your own copy of these files: the owner of this repository could replace them, but not yours.
