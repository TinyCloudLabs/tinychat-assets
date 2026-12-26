# TinyCloud One build assets

This repository hosts versioned large files used to build TinyCloud One. The `titanet-large-v1` release splits [sherpa-onnx's `nemo_en_titanet_large.onnx`](https://github.com/k2-fsa/sherpa-onnx/releases/download/speaker-recongition-models/nemo_en_titanet_large.onnx) into four parts; joining parts 0 through 3 in order restores the original ONNX file byte for byte. [NVIDIA Corporation's NeMo TitaNet-Large](https://huggingface.co/nvidia/speakerverification_en_titanet_large) is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode.en); sherpa-onnx (Fangjun Kuang) converted the model to ONNX. New model files use a new release tag rather than replacing existing assets.

## SHA-256

```text
2c1daaaf668694c1cf90e5997f56135f91c77d824e9309a1034f1374eececab4  titanet-large.onnx.part0
517c448e7b39cf72e66cb9e1648541d255bf1c01118538949cf69b8217d3870c  titanet-large.onnx.part1
cdf177e8e9774a2c458a91a384cec09d85db702fb50815d6ac93d9d61322f807  titanet-large.onnx.part2
1e5bd3a49b522326839a57917a9451177fbe4edb3789e0129a3770a228b35e30  titanet-large.onnx.part3
d51abcf31717ef28162f26acb9d44dd4127c3d44c9b8624f699f3425daca8e77  titanet-large.onnx (joined)
```
