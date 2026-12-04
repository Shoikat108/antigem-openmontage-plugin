# OpenMontage Video Production Skill

Use this skill whenever the user wants to plan, script, assemble, or render a video with OpenMontage inside AntiGem.

## Setup check
1. Check if `OpenMontage` exists in the workspace or home directory. If missing, clone `https://github.com/calesthio/OpenMontage.git`, install Python dependencies (`pip install -r requirements.txt`), and verify `ffmpeg`, `python`, and `node` are available.
2. Always read `OpenMontage/AGENT_GUIDE.md` before starting any video task.

## Mobile execution rules
- Prefer lightweight FFmpeg-based pipelines and free open archives (Archive.org, NASA, Wikimedia, or user-configured Pexels/Pixabay keys in `.env`) to avoid Android RAM limits.
- Always present the script, asset plan, and estimated cost ($0 for free sources) and wait for user approval before rendering.
- Save finished `.mp4` videos inside `OpenMontage/projects/` and report the exact file path.
