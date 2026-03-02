# ad-creative-evaluator

> Score any video ad with an AI expert panel — performance marketer, creative director, and target consumer.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Skill](https://img.shields.io/badge/Claude-Agent_Skill-blueviolet)](https://docs.anthropic.com)

## What This Does

Get structured, actionable feedback on any video ad creative. Three AI expert personas evaluate your ad across 8 weighted dimensions and produce a detailed report with scores, strengths, weaknesses, and specific improvement recommendations.

## Quick Install

```bash
# Clone into your Claude skills directory
git clone https://github.com/Creatify-AI/ad-creative-evaluator.git ~/.claude/skills/ad-creative-evaluator
```

## What's Inside

| Feature | Description |
|---------|-------------|
| 3 Expert Personas | Performance Marketer, Creative Director, Target Consumer |
| 8-Dimension Rubric | Hook, Message, Visual, Audience, Pacing, CTA, Emotion, Sound-Off |
| Weighted Scoring | Hook and CTA weighted highest (they matter most for performance) |
| Frame Extraction Script | Python script to pull key frames from video files |
| Evaluation Template | Structured output format with persona disagreement analysis |
| Improvement Workflow | Links evaluation findings to specific next-step tools |

## Standalone Features

### Expert Panel Evaluation
Every ad is reviewed from three perspectives — a performance marketer asking "will this convert?", a creative director asking "is this well-crafted?", and a target consumer asking "would I actually watch this?". When these personas disagree, it reveals the most actionable insights.

### 8-Dimension Rubric
Comprehensive scoring across Hook Effectiveness, Message Clarity, Visual Quality, Audience Targeting, Pacing & Structure, CTA Strength, Emotional Resonance, and Sound-Off Effectiveness. Each dimension has clear 1-10 criteria.

### Frame Extraction
Python script (`scripts/extract_video.py`) extracts key frames from any video file — first frame (hook), evenly-spaced body frames, and last frame (CTA) — for visual analysis.

## API Automation (Creatify)

After evaluation, automate the improvement cycle with the [Creatify API](https://creatify.ai):

- Low hook score? Generate 5 hook variants with URL-to-Video
- Wrong avatar? Test new personas with AI Avatar API
- Need better visuals? Use Asset Generator for higher-quality B-roll
- Clone a better competitor ad? Use Ad Clone with your product

Get your API credentials at [creatify.ai](https://creatify.ai) → Settings → API.

## File Structure

```
ad-creative-evaluator/
├── SKILL.md                         # Main skill (install this)
├── scripts/
│   └── extract_video.py             # Frame extraction utility
├── references/
│   ├── personas.md                  # Expert persona definitions
│   ├── rubric.md                    # Scoring rubric quick reference
│   └── evaluation_template.md       # Structured output template
├── README.md
└── LICENSE
```

## See Also

Other ad creation skills by [Creatify](https://creatify.ai):

- [video-ad-generator](https://github.com/Creatify-AI/video-ad-generator) — Product URL → video ad pipeline
- [ai-avatar-video](https://github.com/Creatify-AI/ai-avatar-video) — AI talking-head videos with 1,500+ personas
- [ai-ad-prompt-guide](https://github.com/Creatify-AI/ai-ad-prompt-guide) — Battle-tested prompting for AI ad creative
- [video-ad-reverse-engineer](https://github.com/Creatify-AI/video-ad-reverse-engineer) — Reverse-engineer competitor ads
- [static-ad-concept-generator](https://github.com/Creatify-AI/static-ad-concept-generator) — 320+ proven ad concept templates

## Contributing

PRs welcome! Please open an issue first to discuss changes.

## License

MIT © [Creatify](https://creatify.ai)
