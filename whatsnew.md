# swift-transformers: What's New (1.2.0 -> 1.4.0)

**Branch:** `tag-20261127` · **Upstream:** huggingface/swift-transformers tag `1.4.0` (53 commits since `1.2.0`)

## Why

`LFM3` in mlx-swift-lm (upstream 5ecb13b) refuses a tokenizer without swift-transformers fixes #397
(BPE `ignore_merges`) and #398 (Split regex matched on code points). Both first ship in 1.4.0, the lowest
version that satisfies it.

## Fork patch

Platforms raised to `.iOS(.v17), .macOS(.v14)` in both `Package.swift` and the new `Package@swift-6.1.swift`
(the one Swift 6.1+ toolchains read), to match the local swift-huggingface (tools-6.1 manifest needs iOS 17 /
macOS 14). Tagged `wangqi modified 2026-11-27`.

## Dependency changes

- `Package@swift-6.1.swift`: yyjson `exact: 0.13.0` (app pin moves 0.12.0 -> 0.13.0); swift-huggingface
  `0.9.0..<2.0.0` with the `Xet` trait forwarded; swift-xet declared directly but only used behind the `Xet`
  trait (not resolved when the trait is off).
- swift-jinja `2.4.2..<4.0.0`, swift-huggingface 1.x allowed; swift-crypto / swift-collections unchanged.

## API impact

Public API is source-compatible for this app's consumers (`AutoTokenizer.from(modelFolder:)`,
`from(tokenizerConfig:tokenizerData:)`, `HubApi.configuration(fileURL:)`, `Tokenizer`). Changed:
`TokenizerError` gains `invalidRegex` / `malformedPrecompiledCharsmap`; the `PreTokenizer` / `Normalizer` /
`Decoder` protocols now require `init(config:) throws`; `AutoTokenizer.from(pretrained:revision:)` added.
No forced fixes in consumers.

## Behaviour changes (tokenization)

- #397 honor `ignore_merges`; #395 / #398 / #355 / #356 code-point (not grapheme) matching in Split,
  Replace, Metaspace, BPE merges and the Unigram lattice. Token IDs change for emoji, combining marks, ZWJ.
- #391 / #405 `clean_up_tokenization_spaces` defaults to false and is skipped for BPE models (decoded text
  keeps " ." / " n't" spacing as encoded, matching transformers).
- #407 / #409 an invalid regex in tokenizer.json now throws at load instead of being ignored.
- #390 / #388 / #414 / #358 byte_fallback honored and flushed; #411 / #420 fuse_unk per word; #410
  Precompiled normalizer uses `precompiled_charsmap`; #413 StripAccents; #353 / #354 Bert NFD and kana;
  #345 MetaspaceDecoder `prepend_scheme`; #400 RobertaProcessing `addSpecialTokens`.
- #403 / #382 register `Qwen3_5Tokenizer` and `GPTNeoXTokenizer` as BPE.
- Speed: priority-queue BPE merge (#346), O(N) Unigram (#348), faster load (#416, #419).
