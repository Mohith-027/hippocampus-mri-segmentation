# Hippocampus MRI segmentation
Academic medical-image segmentation experiment using a sequential U-Net and LinkNet architecture.

- U-Net: EfficientNet-B0 encoder, ImageNet initialization
- LinkNet: ResNet34 encoder
- Four input channels and four output channels
- Combined Dice and binary cross-entropy loss
- PyTorch and Gradio inference experiments

Open `hippocampus_segmentation.ipynb`. Install dependencies and provide an authorized checkpoint at `checkpoints/finalhipposeg.pt`. The original recovered notebook defines the architecture and inference experiments; it does not contain a full training loop, and the inference shape handling needs validation. No dataset or checkpoint is distributed. GPU recommended. Educational research only, not a clinical tool.
