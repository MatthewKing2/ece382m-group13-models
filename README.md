# Falcon90 Wiki64 pure Q4 GGUF

Falcon90 Wiki64 pure Q4 is built using Falcon LLM technology from the Technology Innovation Institute.

This repository distributes a modified quantization of TII's
Falcon-H1-Tiny-90M-Instruct model. It is an independent student quantization,
not an official TII release. The public release contains model weights and
attribution only, not private course implementation code.

## Exact artifact

- File: `Falcon-H1-Tiny-90M-Instruct-PURE-Q4_0-WIKI64-local.gguf`
- Size: 52,855,616 bytes
- SHA-256: `8a9537a1047bbc89165e4e247bdbaa806fbf90e7be25e58a4e17f3c9344eadac`
- Format: GGUF, pure Q4_0 including the shared embedding/output projection.
- Changes: importance-weighted quantization using 64 chunks of generic WikiText-2 training text, 512-token context, with output processing. Benchmark questions and answers were not used as calibration data. The model was not fine-tuned.

## Origin and reproduction

[TII publisher repository at the source revision](https://huggingface.co/tiiuae/Falcon-H1-Tiny-90M-Instruct-GGUF/tree/578d134817c19bc48991ccff9a14709d664261cc).
The input was `Falcon-H1-Tiny-90M-Instruct-BF16.gguf`, SHA-256
`05e1d4a25922b073eae8ae8c25715576e4994efd89f6638b0888314361cd04f8`.
The WikiText training text SHA-256 was
`6707892fa3788b5ab9ed78ab5ff37d9fe825f6011a2ad4fcd6a6d467f0e7da57`.

```bash
llama-imatrix -m Falcon-H1-Tiny-90M-Instruct-BF16.gguf -f wiki.train.raw \
  -o falcon90-wiki64.imatrix.gguf --output-format gguf \
  -c 512 -b 512 -t 4 --chunks 64 --process-output --no-ppl
llama-quantize --imatrix falcon90-wiki64.imatrix.gguf --pure \
  --output-tensor-type Q4_0 --token-embedding-type Q4_0 \
  Falcon-H1-Tiny-90M-Instruct-BF16.gguf \
  Falcon-H1-Tiny-90M-Instruct-PURE-Q4_0-WIKI64-local.gguf Q4_0 4
```

The commands describe the quantization; different tool versions can produce
different bytes. The release checksum identifies the tested artifact.

## License and attribution

Original model: Technology Innovation Institute (TII).
The publisher identifies its license as the Falcon-LLM License and links to
[TII's license terms](https://falconllm.tii.ae/falcon-terms-and-conditions.html).
The model and this derivative remain subject to those terms and the
[Falcon Acceptable Use Policy](https://falconllm.tii.ae/falcon-acceptable-use-policy.html).
The use restrictions in that policy apply to use and redistribution of this
derivative. Copies of the publisher's linked terms and policy are distributed
with this release. No Apache or MIT license is substituted for the model terms.

`NOTICE.txt` identifies the modified file. `PUBLISHER_MODEL_CARD.md` preserves
the publisher's model description and attribution at the source revision.
