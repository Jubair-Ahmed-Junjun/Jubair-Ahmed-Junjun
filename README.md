<div align="center">

# Jubair Ahmed Junjun

**Data Analyst · MSc Data Intelligence · ML & Full-Stack Developer**  
London, UK · Data Analyst at **Techmart**

[Portfolio](https://jubairahmedjunjun.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/jubair-ahmed-junjun-4ab6a0177/) · [Springer Publication](https://link.springer.com/chapter/10.1007/978-981-16-7597-3_12) · [Resume](https://drive.google.com/file/d/1Jrpi2roOCiKXFHH42sglymVxugXchWxX/view?usp=sharing) · [Email](mailto:jubair.ahmed.junjun@gmail.com)

</div>

---

### ✨ Highlights

* **Data & ML:** MSc Data Intelligence (Canterbury Christ Church University) & B.Sc. (Hons) CSE; published researcher in MRI brain tumor classification and physiological emotion detection (`ml-algo`, `face-recognition-web-app`)
* **Full-Stack & Core CS:** React, Node.js, Express, MongoDB, PHP, Laravel, ASP.NET, and Java (`eshop-app`, `telemedicineapp`, `datastructure-and-algorithm`)
* **Experience:** Data Analyst at Techmart (London); former Junior Programmer at Mass Group and developer intern at HELPY_MOTO

<!-- AI_HIGHLIGHT:START -->
> **AI Summary:** *Synthesizing data analytics, deep learning, and full-stack engineering across production and research projects.*
<!-- AI_HIGHLIGHT:END -->
```[cite: 1, 3]

---

### 2. Real AI Automation Workflow (`.github/workflows/ai-highlight.yml`)

This workflow actually calls an **LLM (`gpt-4o-mini` via GitHub Models)** using `GITHUB_TOKEN`, reads your recent GitHub repo activity + background, and rewrites the `<!-- AI_HIGHLIGHT:START -->` line automatically on a schedule or manual trigger:

```yaml
name: AI Profile Highlight

on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:

permissions:
  contents: write
  models: read

jobs:
  update-ai-highlight:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Generate highlight with GitHub Models AI
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_USER: Jubair-Ahmed-Junjun
        run: |
          python3 - <<'EOF'
          import json, os, urllib.request

          token = os.environ["GITHUB_TOKEN"]
          user = os.environ["GH_USER"]

          gh_req = urllib.request.Request(
              f"https://api.github.com/users/{user}/repos?per_page=15&sort=updated",
              headers={
                  "Authorization": f"Bearer {token}",
                  "Accept": "application/vnd.github+json",
                  "User-Agent": "ai-profile-highlight"
              }
          )
          repos = json.loads(urllib.request.urlopen(gh_req, timeout=20).read().decode())
          repo_names = [r["name"] for r in repos if not r.get("fork")][:6]

          prompt = (
              "Write ONE sharp, professional single-sentence summary (max 20 words, no hashtags, no emojis) "
              "for Jubair Ahmed Junjun: Data Analyst at Techmart in London, MSc Data Intelligence, "
              f"researcher in medical imaging/ML, and full-stack/ML developer with repos: {', '.join(repo_names)}."
          )

          payload = {
              "model": "gpt-4o-mini",
              "messages": [
                  {"role": "system", "content": "You write concise, executive-grade developer profile highlights."},
                  {"role": "user", "content": prompt}
              ],
              "max_tokens": 60,
              "temperature": 0.6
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
          ai_text = res["choices"][0]["message"]["content"].strip().strip('"')

          with open("README.md", "r", encoding="utf-8") as f:
              content = f.read()

          start_marker = "<!-- AI_HIGHLIGHT:START -->"
          end_marker = "<!-- AI_HIGHLIGHT:END -->"
          if start_marker in content and end_marker in content and ai_text:
              new_block = f"{start_marker}\n> **AI Summary:** *{ai_text}*\n{end_marker}"
              updated = content.split(start_marker)[0] + new_block + content.split(end_marker)[1]
              with open("README.md", "w", encoding="utf-8") as f:
                  f.write(updated)
          EOF

      - name: Commit updated README
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet || (git add README.md && git commit -m "chore: refresh AI profile highlight" && git push)
