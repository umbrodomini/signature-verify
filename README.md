# signature-verify

Public verification site for documents signed with sigstamp.

Open `verify.html?id=<ID>` from a document's QR code, or open `verify.html` and drop the PDF. The file is hashed in your browser and never uploaded; it is VERIFIED only if its SHA-256 matches a record here signed with the Ed25519 public key shown on the page.

## Layout
- `verify.html`: the checker page (written by `sigstamp.py publish`, with the public key filled in)
- `r/<sha256>.json`: one signed record per document (id, hash, UTC time, signer, signature)
- `i/<id>.json`: document ID to hash
- `.nojekyll`: serve files as they are

No filenames or document content are stored here. Records are added by `sigstamp.py sign --publish`; commits are tagged `[sigstamp]`.
