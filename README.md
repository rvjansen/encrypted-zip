# EZIP: An encrypted zip/unzip tool

NetRexx sources; Java 11 or later; IBM JZOS required to compile Zip. Private format, not WinZip AES. Compile ZipCrypto first, then Zip and Unzip with the NetRexx runtime and JZOS on the classpath. A ninja buildfile is provided.

Use Zip('archive.zip'), add(path), addDD('INPUT0'), setEncryptionKey(byte[32]) with a securely provisioned random key, then create(). Use Unzip('archive.zip'), setEncryptionKey(theSameKey), extract('output'). Omit the key for ordinary archives. Never use an all-zero or human-chosen key. No command-line key handling is provided. DD inputs are explicit and binary; output is a filesystem file. Archive names are basenames or DD names; extraction accepts flat names only, into a trusted directory. No overwrite on extraction. Archive creation requires atomic move support. Deletion on exit retains the original API but should only be used when inputs cannot be changed or replaced by other processes.

## Private format v1

ZIP extra field 0x455a (little endian), four ASCII bytes EZIP. Outer ZIP uses DEFLATE level 0. Payload: ASCII EZIP, version byte 1, 32 random salt bytes. All payload integers are big endian. Entry key = HMAC-SHA256(master key, UTF-8 'EZIP-v1' || salt). Each record: 4-byte plaintext length, 4-byte ciphertext length, ciphertext including 16-byte GCM tag. Plaintext is independently zlib-compressed in blocks of up to 65536 bytes. Nonce = four zero bytes || 8-byte block index, starting at zero. AAD = 4-byte magic, 4-byte version, 4-byte plaintext length, four zero bytes, UTF-8 entry name. Final record has zero plaintext length and authenticates empty (uncompressed) data. No bytes may follow. An entry key must never be reused with the same nonce; fresh random salt per entry is essential.

No archive-level authentication: whole entries can be removed or replaced with another valid entry of the same name under the same master key. Metadata is visible. Extraction publishes each file after its own verification, not the entire archive transactionally. A key supplied to Unzip requires all entries to be encrypted. Ordinary ZIP extraction does not explicitly verify CRC in this prototype.

Before production: compile with target NetRexx/JZOS, test empty and large files, binary DDs, multiple entries, wrong key, truncation, reordered blocks, modified names, stripped extra fields, duplicate names, failed writes, and original-file deletion. Review format and provider behavior independently.

## How to provision a key

```sh
umask 077
openssl rand -out key.bin 32
```

This will record a key in the file `key.bin`.
The length of this key can be verified with

```sh
wc -c key.bin
```
