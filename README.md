# IITD Feb 26 RL Minesweeper Agent

## Approach

We trained a Minesweeper-playing LLM using LoRA + GRPO in 3 phases:

Phase 1 – Basic gameplay learning  
- Model learned valid JSON output  
- Learned safe reveals and penalties  

Phase 2 – Mid/Late game reasoning  
- Added harder boards  
- Encouraged deduction near numbered cells  

Phase 3 – Stability & win optimization  
- Tight JSON prompt  
- Reward shaping for logical moves  
- Reduced verbosity and token length  

Final model achieves stable gameplay and wins on evaluation boards.

## Files
- agents/ → inference code
- notebooks/ → training notebooks
- minesweeper_config.yaml → generation settings
- PDF → training strategy

Model weights excluded as per submission rules.
