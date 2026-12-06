# YOLO Vision Notebooks

Four computer-vision notebooks built with [Ultralytics YOLO](https://docs.ultralytics.com/), each run end to end with its outputs saved.

| Notebook | What it does | Result |
| --- | --- | --- |
| `osama_nady_fire_smoke_detection.ipynb` | Downloads a Roboflow fire & smoke dataset and trains YOLO11n on it for 12 epochs, then validates and runs detection on video. | mAP50 **0.538** (fire 0.666, smoke 0.411) |
| `osama_nady_object_counting.ipynb` | Counts people crossing a line in a video with Ultralytics object counting. | IN 1, OUT 2 |
| `osama_nady_visioneye_mapping.ipynb` | Maps detected people to a viewpoint with VisionEye. | 3 annotated frames |
| `osama_nady_neural_ocean_detection.ipynb` | Trains YOLO11n for 10 epochs on the Roboflow Neural Ocean dataset and tests the weights on new images. | mAP50 **0.496**, precision 0.702 |

## Running

Open any notebook in Google Colab and switch the runtime to GPU (`Runtime > Change runtime type > T4 GPU`), then `Runtime > Run all`.

The two training notebooks need a free [Roboflow](https://app.roboflow.com/) API key: paste it into the `ROBOFLOW_API_KEY` cell at the top. The counting and VisionEye notebooks use a pretrained model and a public sample clip, so they need no key.

Datasets: fire & smoke and Neural Ocean come from Roboflow Universe; the sample videos are Ultralytics assets.
