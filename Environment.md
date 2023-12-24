## System platform

### Linux

### Windows

### MacOS

## Device

### NVIDIA GPU

For NVIDIA GPUs, we recommend using `CUDA>=11.8`

Install torch with CUDA support and test with

```python
import torch
assert torch.cuda.is_available() is True
```

FlashAttention-2 requires sm>=8.0
LLM.int8 (8-bit quantization) requires sm>=7.5

https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/

### Ascend NPU

Use `torch-npu`

### AMD GPU

We support torch rocm version

### Apple M2

install torch and test mps with
```python
import torch  
assert torch.backends.mps.is_available() is True
```

### Python packages

