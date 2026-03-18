It seems I need permission to edit this file. Let me verify the file and confirm with you before proceeding.

The existing `moonshotai/Kimi-Linear.md` already covers `Kimi-Linear-48B-A3B-Instruct` but only for NVIDIA multi-GPU setups (4x and 8x tensor parallel). The new validation adds AMD MI300X/MI355X with a single GPU using a simpler command.

My plan is to **update the existing `Kimi-Linear.md`** to add an AMD MI300X/MI355X section with the validated 1-GPU command:

```bash
vllm serve moonshotai/Kimi-Linear-48B-A3B-Instruct \
  --port 8000
```

The existing NVIDIA sections would be reorganized under a `NVIDIA` subsection for clarity.

Do you want me to proceed with editing `moonshotai/Kimi-Linear.md`? You'll need to grant write permission to that file.
