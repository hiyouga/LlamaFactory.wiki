### NVIDIA A100 * 1

|    Method   | Bits |  TGS | GRAM |   Speed   |
| ----------- | ---- | ---- | ---- | --------- |
| HF          |  16  | 2392 | 18GB |      100% |
| HF+FA2      |  16  | 2954 | 17GB |      123% |
| Unsloth+FA2 |  16  | 4007 | 16GB |  **168%** |
| HF          |   4  | 2415 |  9GB |      101% |
| Unsloth+FA2 |   4  | 3726 |  7GB |  **160%** |

### NVIDIA A100 * 2

|    Method   | Bits |  TGS | GRAM |   Speed   |
| ----------- | ---- | ---- | ---- | --------- |
| HF          |  16  | 2155 | 29GB |      100% |
| HF+FA2      |  16  | 2556 | 28GB |      119% |
| Unsloth+FA2 |  16  | 3400 | 27GB |  **158%** |

- TGS: tokens per GPU per second
- Model: LLaMA2-7B
- Batch size: 4
- Gradient accumulation: 2
- LoRA rank: 8
- LoRA modules: all
- Max length: 1024
