# Incident, 2026-12-05: the library out of reach after a new Neo4j instance

## What happened

The owner made a new Aura instance (Google Cloud, Singapore, version 2026.11) and put its six
settings in `.env`. Every connection then failed with `ServiceUnavailable`, "Unable to retrieve
routing information", while the console showed the instance. Two causes, one after the other.

| When | Seen | Cause |
|---|---|---|
| about 21:30 to 22:00 | `ServiceUnavailable`; the instance's name did not resolve (`gaierror`), `neo4j.io` did | the instance was still being made: its address did not exist yet |
| about 22:05 | the name resolved, the port opened, `SSLCertVerificationError` under the driver's `ServiceUnavailable` | the new certificate's authority (SSL.com) is not in the interpreter's own list |
| 22:10 | connected in 2.1 s, 0 nodes | the same connection checked against certifi's list |
| 22:20 | the live contract, 10 failed, then 10 passed | a file missing from the local embedding cache, restored |

`.env` was never the cause: its six settings equal the instance's file, checked by name.

## Who was affected

Only this machine, during development: no learner, no guardian. The routes said the library was
out of reach (503, decision of 2026-10-24), the learner's page opened kept knowledge, and the
guardian's maps stayed. The suite kept passing, because tests run on a library in memory.

## What hid it

The driver says `ServiceUnavailable` for a name that does not resolve and for a certificate it
refuses alike. Each was found by trying the steps one at a time: the name, the port, TLS with the
interpreter's list, TLS with certifi's, printing only kinds of error and never the address.

The embedding cache (`models/`, not in git) had lost the tokenizer of the multilingual model: its
link pointed to a file no longer there (the blobs folder last changed on 2026-11-05). fastembed
said "Could not load model … from any source". The same file was copied from a sibling project's
cache, read only; its sha256 matches its name.

## What is changed

- An encrypted address (`neo4j+s`) is always checked against certifi (`_trusted` in
  `library/store.py`), and certifi is a declared dependency. Held by
  `test_an_encrypted_library_is_checked_against_certifi_not_the_interpreters_list` and its mutant.
- The runbook's Neo4j row names the certificate check and a new instance's first minutes.

## Not changed, to know

- A new Aura instance can take some minutes before its name resolves. "Running" in the console
  came before the address did.
- If the embedding cache is incomplete, the server cannot embed: copy a complete cache into
  `models/`, never download at runtime.
- During the diagnosis one command printed the instance's public address in the session. Only
  shapes are printed since.
