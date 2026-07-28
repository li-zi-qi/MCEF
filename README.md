The source code will be made available as soon as the paper is published.

---

## Experimental Environment

* **CPU**: Intel Core i9-14900HX @ 4.16 GHz
* **Memory**: 32 GB
* **GPU**: NVIDIA GeForce RTX 4060 (8 GB)
* **Operating System**: Windows 11
* **Python Version**: 3.9.21
* **PyTorch Version**: 2.6.0+cu118 (CUDA 11.8)

---

## Parameter Settings

### Houston2013 Dataset
* Learning rate = 1e-3
* Batch size = 16
* Patch size = 11 × 11
* Temperature coefficient τ = 0.2
* Contrastive loss weight λ = 0.5

### Trento Dataset
* Learning rate = 1e-3
* Batch size = 64
* Patch size = 11 × 11
* Temperature coefficient τ = 0.9
* Contrastive loss weight λ = 0.1

### MUUFL Dataset
* Learning rate = 5e-4
* Batch size = 16
* Patch size = 9 × 9
* Temperature coefficient τ = 0.9
* Contrastive loss weight λ = 0.5

---
