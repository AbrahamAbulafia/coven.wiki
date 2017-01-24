All documents in Coven have 1) an AUTHOR, 2) a DOCUMENT ID, and 3) a SIGNATURE.

An Author is identified by a 64 bit Hash of the Author's public key.

A Document ID is a two part ID ie. `<AUTHOR ID> - <DOCUMENT ID>`

A Signature is an DSA signature of the Merkle Root of the Document Data.

A document has the following qualities:

1. the DocumentID is [[guaranteed to be unique]].

2. the DocumentID can be verified to be correct given the Document data is known.
