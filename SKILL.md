---
name: rare-visual-autonomous-workflow
description: Use when Jeff wants to run the full Rare Visual autonomous content pipeline on new inbox images, or asks to process/upload/archive/generate/dashboard Rare Visual content without step-by-step guidance.
---

# Rare Visual Autonomous Workflow

Use this skill when Jeff wants the full Rare Visual pipeline executed end-to-end with minimal prompting.

## What it does
- Reads new images from the Windows inbox folder: `D:\工作\Rarevisual\社媒内容\图片上传\`
- Generates boss-view content packages in MD + JSON
- Pushes approved packages to Notion
- Generates and mirrors an HTML dashboard to `D:\工作\Rarevisual\reports\dashboard.html`
- Archives processed originals to visible Windows folder: `D:\工作\Rarevisual\社媒内容\已处理\`
- Auto-learns from feedback into `learned_prompt.md`

## Activation
Activate by saying one of:
- `运行 Rare Visual 工作流`
- `执行 rare-visual-autonomous-workflow`
- `跑一遍 Rare Visual 全流程`

## Inputs
- Inbox folder: `D:\工作\Rarevisual\社媒内容\图片上传\`
- Output folder: `D:\工作\Rarevisual\社媒内容\output\`
- Archive folder: `D:\工作\Rarevisual\社媒内容\已处理\`
- Report folder: `D:\工作\Rarevisual\reports\`
- Reflection folder: `D:\工作\Rarevisual\社媒内容\reflection\`

## Expected outputs
- `RV_*.md` boss-view package
- `RV_*.json` machine-readable package
- `dashboard.html` boss dashboard
- updated learned prompt state

## Operating rules
1. Prefer autonomous execution; do not ask for step-by-step confirmations.
2. Keep outputs business-focused and concise.
3. Preserve visible archive of originals on D drive.
4. After processing, verify that inbox is empty and archive contains the originals.
5. Feed any new feedback into the learning loop.

## Notes
This skill is a workflow wrapper over the existing Rare Visual scripts. If the workflow changes, patch this skill to keep it current.
