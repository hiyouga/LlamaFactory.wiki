|    Method   | Bits |  TGS | GRAM | Speed |
| ----------- | ---- | ---- | ---- | ----- |
| HF          |  16  | 2873 |   GB |  100% |
| HF+FA2      |  16  | 3652 |   GB |  127% |
| Unsloth+FA2 |  16  | 4466 |   GB |  155% |
| HF          |   4  | 2746 |   GB |   96% |
| Unsloth+FA2 |   4  | 3280 |   GB |  114% |

- TGS: tokens per GPU per second
- Model: LLaMA2-7B
- GPU: NVIDIA A100 * 1
- Batch size: 4
- Gradient accumulation: 2
- LoRA rank: 8
- LoRA Modules: q_proj,v_proj
- Max length: 1024
