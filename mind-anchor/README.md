# Mind anchor checkpoints

External checkpoints for the clean YAML mind in
`Keywebco/nextxus-brain` (`mind/`). Each `anchor-YYYY-MM-DD.yaml`
pins, outside the mind's own repository, the ledger entry count and
head hash plus seed/regenerator hashes at that date.

Why: inside one branch, a coordinated rewrite of ledger + index +
seed together is internally consistent and undetectable. Against an
external checkpoint it fails: the anchored ledger prefix must still
exist exactly.

Rules: append new checkpoint files, never edit old ones; verifier
runs with `--anchor-file` pointing at the latest checkpoint (CI
fetches it raw from this repo). No secrets, no Astris gold — hashes
and pointers only.
