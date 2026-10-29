# graviola fork

Local fork of [graviola](https://github.com/ctz/graviola), maintained with
the same local-git pinning discipline as net-chassis. Upstream base is the
graviola main snapshot imported in the first commit (graviola 0.4.2,
rustls-graviola 0.4.0).

## Why this fork exists

Upstream issue
[#226](https://github.com/ctz/graviola/issues/226) requests a public
header-protection mask API for provider-neutral QUIC dataplanes. The QUIC
types it builds on exist only in the unmerged draft PR
[#156](https://github.com/ctz/graviola/pull/156), which has no merge
timeline. This fork carries the missing pieces locally so downstream work
is not blocked on upstream scheduling.

## Fork delta (the entire divergence from upstream)

1. `Port QUIC header protection from upstream PR #156` — faithful port of
   `graviola/src/mid/quic.rs` from PR #156 (written by the upstream
   author), plus its two one-line re-exports (`mid/mod.rs`,
   `aead::quic` in `lib.rs`). The PR's rustls-graviola QUIC integration,
   examples and dev-dependencies are deliberately not ported.
2. `Expose QUIC header-protection mask generation (new_mask)` —
   `AesHeaderProtection::new_mask` and
   `ChaCha20HeaderProtection::new_mask`, exactly the API proposed in
   issue #226. The in-place methods reuse it. This commit is structured
   to be submittable upstream as the follow-up PR offered in #226 once
   the API shape and target branch are confirmed.

No other upstream file is modified. Keeping the delta confined to one new
module plus two re-export lines is what makes rebasing onto future
upstream releases cheap; do not widen it.

## Verification

`cargo test -p graviola --lib quic` — 6 tests pass: the three RFC 9001
appendix A known-answer tests and three mask tests asserting the mask
bytes derivable from those vectors.

The full graviola lib suite has 8 failing CAVP tests
(curve/ecdsa/hash/hmac/sha3) in this environment. They fail identically
on the pristine upstream import commit, so they are a pre-existing
environment issue, not a fork regression.

## Consumers

- The provider-neutral DNS-over-QUIC dataplane (border-ark / border-doq):
  uses `graviola::aead::quic` header protection with `new_mask`,
  replacing the aws-lc-rs stand-in that was used because graviola had no
  mask API. Its existing `with_provider(aws_lc_rs)` rustls call sites do
  not need restructuring to adopt this fork's provider later; the
  provider argument is a one-line swap, with a comment noting graviola
  and aws_lc_rs as the two options.
- TurbineQ-WS: uses this fork's `rustls-graviola` as its rustls
  `CryptoProvider` via `builder_with_provider` (the with_provider
  mainline). The QUIC module is not used by TurbineQ-WS, which is a
  TCP/WebSocket project.

## Exit condition

When upstream merges PR #156 (or equivalent QUIC support) and exposes
mask generation, and a release contains both, retire this fork: switch
consumers back to the upstream crates.io release and delete the fork.
Until then, rebase the two delta commits onto new upstream releases as
needed; consumers pin the fork by git revision.
