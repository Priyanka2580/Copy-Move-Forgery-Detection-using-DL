# Copy-Move Forgery Detection (CMFD)

This project detects copy-move forgeries in images using deep learning segmentation models. It uses the CoMoFoD dataset, where regions copied and pasted within the same image are identified at the pixel level via segmentation masks. Two models are implemented and trained: a U-Net with a ResNet34 encoder, and a SegFormer with a MiT-B0 encoder. Both notebooks handle dataset parsing, stratified train/val/test splitting, training with early stopping, and evaluation using standard segmentation metrics like F1, precision, recall, and accuracy.
