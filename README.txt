AI 375 Computer Vision | Assignment 2 | VisDrone YOLOv8

Profile: full. Seed: 375. Dataset fingerprint: e247186e209efff31348.

Source: Kaggle: banuprasadb/visdrone-dataset. Upstream: https://github.com/VisDrone/VisDrone-Dataset

VisDrone2019-DET contains aerial photos with closely spaced small objects. Held-out evaluation uses labeled test-dev.

Selected split sizes and full inventory counts:

split  available_images  selected_images  instances
train              6471             6471     343200
  val               548              548      38759
 test              1610             1610      75102

Conversion audit: {"test:clipped": 504, "test:duplicate": 0, "train:clipped": 2741, "train:degenerate": 1, "train:duplicate": 4, "val:clipped": 379, "val:duplicate": 0}

Native ignored categories 0 and 11 and invalid/ignored entries were excluded; coordinates were clipped, normalized, and validated.

Class order: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor

Baseline mapping: {"0": "pedestrian", "1": "bicycle", "2": "car", "3": "motor", "5": "bus", "7": "truck"}. COCO has no direct VisDrone labels for people, van, tricycle or awning-tricycle.

Environment: Colab, Linux-6.6.159+-x86_64-with-glibc2.39, Python 3.13.18, cuda:0 (Tesla T4).

Executed library versions:

ultralytics 8.3.228

opencv-python 5.1.0.95

numpy 2.4.6

pandas 2.2.3

matplotlib 3.10.0

seaborn 0.13.2

tqdm 4.67.3

PyYAML 6.0.4

kagglehub 1.0.3

Pillow 13.0.0

imageio-ffmpeg 0.8.2

jinja2 3.1.6

torch 2.14.1+cu130

torchvision 0.29.1+cu130

Saved training settings:

         setting                                                     value
           model /content/drive/MyDrive/visdrone_yolov8/weights/yolov8s.pt
          epochs                                                        50
           batch                                                        16
           imgsz                                                       640
             lr0                                                     0.001
       optimizer                                                     AdamW
          cos_lr                                                      True
        patience                                                        15
    close_mosaic                                                        10
         workers                                                         2
             amp                                                      True
            seed                                                       375
   deterministic                                                      True
          device                                                         0
completed_epochs                                                        19

Completed epochs: 19. Training events: []

Shared inference settings: {"imgsz": 640, "conf": 0.001, "iou": 0.7, "max_det": 300}. Fixed confidence: 0.25.

Bootstrap: 1000 paired image resamples. Timing: 200 distinct images per model/device.

Demo: 180 verified frames at 10 fps for 18 seconds.

Colab reproduction: upload the supplied notebook, choose a GPU runtime, run all, and authorize Drive on first launch. Set QUICK_RUN=False and run all for the full experiment.

VS Code reproduction: open the notebook's folder, create a Python 3.11 or 3.12 venv, install ipykernel, select that kernel, and run all. The notebook installs missing packages for that platform.

Manual data: extract the labeled upstream train, val and test-dev archives and set MANUAL_DATASET_PATH to their parent folder.

For an equivalent split selection on a different backend, set SUBSETS to the same per-split limits shown in the report. Preserve the same source and seed.

requirements.txt records this run's builds. Use platform-compatible PyTorch and torchvision builds for cross-platform reproduction.

Webcam from the extracted folder: python realtime_demo.py --weights best.pt --policy validation_detection_policy.json --source 0

Keep the executed notebook with its saved outputs alongside this ZIP. This archive includes the reference dataset YAML from the run. Its paths are specific to that runtime.

Root files: best.pt, args.yaml, results.csv, results_summary.json, requirements.txt, report_material.md, visdrone_demo.mp4 and realtime_demo.py.

tables/ contains CSV results; figures/ contains 200-dpi PNGs; splits/ contains ordered lists and image hashes.
