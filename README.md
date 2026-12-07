<div align="center">

# ◈ JUBAIR AHMED JUNJUN ◈

**Data Analyst · MSc Data Intelligence · Machine Learning & Full-Stack Engineer**  
📍 London, UK · **Techmart**

<br />

[![Live AI Interface](https://img.shields.io/badge/⚡_Launch_AI_&_Deep_Thought_Interface-0F172A?style=for-the-badge&logoColor=38BDF8)](https://jubair-ahmed-junjun.github.io/Jubair-Ahmed-Junjun/)
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-1D4ED8?style=for-the-badge)](https://jubairahmedjunjun.netlify.app/)
[![Springer](https://img.shields.io/badge/🔬_Springer_Paper-D97706?style=for-the-badge)](https://link.springer.com/chapter/10.1007/978-981-16-7597-3_12)
[![Resume](https://img.shields.io/badge/📄_Resume-059669?style=for-the-badge)](https://drive.google.com/file/d/1Jrpi2roOCiKXFHH42sglymVxugXchWxX/view?usp=sharing)
[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jubair-ahmed-junjun-4ab6a0177/)

</div>

---

### 🧠 AI Deep Thought Stream

<!-- AI_DEEP_THOUGHT:START -->
> **Deep Thought Synthesis:** *Bridging clinical & physiological signal modeling with scalable full-stack software—turning complex data into clear, defensible decisions.*
<!-- AI_DEEP_THOUGHT:END -->

---

### 🗂️ Matrix Overview

| Dimension | Profile & Repository Signals |
| :--- | :--- |
| **Role & Study** | Data Analyst @ Techmart (London) · MSc Data Intelligence (Canterbury Christ Church) · B.Sc. CSE |
| **AI & Research** | Transfer Learning (MRI Brain Tumor) · CNN-LSTM (Physiological Emotion) · `face-recognition-web-app` · `ml-algo` |
| **Engineering** | React · Node.js · Express · MongoDB · PHP · Laravel · `eshop-app` · `telemedicineapp` · `datastructure-and-algorithm` |
| **Beyond Code** | Iron Man ⚡ · Food 🍜 · Travel ✈️ |
```[cite: 1, 2, 3]

---

### 2. Automated Deep Thought Workflow (`.github/workflows/deep-thought.yml`)

This workflow runs a **reasoning-style AI prompt** (`gpt-4o-mini` via GitHub Models using `GITHUB_TOKEN`) that first analyzes your repositories, data/ML background, and research themes, then distills a crisp **Deep Thought Synthesis** into `README.md` automatically:

```yaml
name: AI Deep Thought Sync

on:
  schedule:
    - cron: "0 10 * * *"
  workflow_dispatch:

permissions:
  contents: write
  models: read

jobs:
  deep-thought:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_USER: Jubair-Ahmed-Junjun
        run: |
          python3 - <<'EOF'
          import json, os, urllib.request

          token = os.environ["GITHUB_TOKEN"]
          user = os.environ["GH_USER"]

          req = urllib.request.Request(
              f"https://api.github.com/users/{user}/repos?per_page=20&sort=updated",
              headers={
                  "Authorization": f"Bearer {token}",
                  "Accept": "application/vnd.github+json",
                  "User-Agent": "ai-deep-thought"
              }
          )
          repos = json.loads(urllib.request.urlopen(req, timeout=20).read().decode())
          top_repos = [r["name"] for r in repos if not r.get("fork")][:6]

          prompt = (
              "Think step-by-step internally about how Jubair Ahmed Junjun's profile connects: "
              "(1) Data Analyst in London & MSc Data Intelligence, "
              "(2) Deep learning research (MRI transfer learning, CNN-LSTM emotion detection), and "
              f"(3) Full-stack & ML repos ({', '.join(top_repos)}). "
              "Output ONLY ONE insightful, refined sentence (16-24 words, no emojis, no hashtags, no bullet points)."
          )

          payload = {
              "model": "gpt-4o-mini",
              "messages": [
                  {"role": "system", "content": "You reason carefully and output a single sharp synthesis sentence."},
                  {"role": "user", "content": prompt}
              ],
              "max_tokens": 80,
              "temperature": 0.7
          }

          ai_req = urllib.request.Request(
              "https://models.inference.ai.azure.com/chat/completions",
              data=json.dumps(payload).encode("utf-8"),
              headers={
                  "Authorization": f"Bearer {token}",
                  "Content-Type": "application/json"
              }
          )
          res = json.loads(urllib.request.urlopen(ai_req, timeout=25).read().decode("utf-8"))
          thought = res["choices"][0]["message"]["content"].strip().strip('"')

          with open("README.md", "r", encoding="utf-8") as f:
              md = f.read()

          start, end = "<!-- AI_DEEP_THOUGHT:START -->", "<!-- AI_DEEP_THOUGHT:END -->"
          if start in md and end in md and thought:
              block = f"{start}\n> **Deep Thought Synthesis:** *{thought}*\n{end}"
              md = md.split(start)[0] + block + md.split(end)[1]
              with open("README.md", "w", encoding="utf-8") as f:
                  f.write(md)
          EOF
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet || (git add README.md && git commit -m "chore(ai): update deep thought synthesis" && git push)
