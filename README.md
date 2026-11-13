# vsnvr-models

Hash-pinned model files for VS-NVR's AI-detection sidecar, published as release assets.
The integrity manifest (`deploy/aidetect/models/manifest.json`) and the fetch tool
(`scripts/fetch-model.py`) live in the VS-NVR repository. Each asset name carries the
first 8 hex digits of its sha256, so a published name never changes content.

Every model here was published by its authors under the Apache License 2.0
([LICENSE](LICENSE)) and is redistributed under it. Virtual Shield Systems converted
some of them to ONNX and fine-tuned one; [NOTICE](NOTICE) records each file's upstream
source, revision, changes and training data.

| Asset | Release | Model | Upstream | Changes | Training data |
|---|---|---|---|---|---|
| `rtdetr-r18-o365-a8b2b37f.onnx` | v1 | RT-DETR-R18 object detector | [`PekingU/rtdetr_r18vd_coco_o365`](https://huggingface.co/PekingU/rtdetr_r18vd_coco_o365) @ `386c438` | Exported to ONNX, outputs merged | Objects365 pretraining, COCO 2017 fine-tuning |
| `plate-rtdetr-v2-r18-50f9bf9d.onnx` | v1 | RT-DETRv2-R18 plate detector | [`Topurrra/rtdetr-license-plate-detection-onnx`](https://huggingface.co/Topurrra/rtdetr-license-plate-detection-onnx) @ `aecb24a` | None | Open Images V7 plates, from a COCO-trained RT-DETRv2 |
| `siglip2-b16-224-*` (5 files) | v1 | SigLIP 2 image/text embeddings | [`google/siglip2-base-patch16-224`](https://huggingface.co/google/siglip2-base-patch16-224) @ `75de2d5` | Exported to ONNX, text table int8 | WebLI (not public) |
| `blazeface-full-range-b83612da.onnx` | v2 | BlazeFace face detector | [MediaPipe `face_detection_full_range.tflite`](https://storage.googleapis.com/mediapipe-assets/face_detection_full_range.tflite) | Converted to ONNX | Google, mobile AR app images |
| `auraface-v1-mevid-ft-6fe612fb.onnx` | v2 | AuraFace v1 face embedder | [`fal/AuraFace-v1`](https://huggingface.co/fal/AuraFace-v1) @ `af6d057` | Fine-tuned, exported to ONNX | fal's sources; MEVID fine-tuning |

The models are provided "as is", without warranties of any kind; see the License.
