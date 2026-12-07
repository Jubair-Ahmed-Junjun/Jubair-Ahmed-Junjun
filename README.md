<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090D16,45:1D4ED8,100:06B6D4&height=165&section=header&text=Jubair%20Ahmed%20Junjun&fontSize=36&fontColor=FFFFFF&animation=twinkling&fontAlignY=38&desc=Data%20Analyst%20%E2%9C%A8%20MSc%20Data%20Intelligence%20%E2%9C%A8%20ML%20%26%20Full-Stack&descAlignY=60&descSize=14" width="100%" />

<br />

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-090D16?style=for-the-badge&logoColor=38BDF8)](https://jubairahmedjunjun.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/jubair-ahmed-junjun-4ab6a0177/)
[![Springer](https://img.shields.io/badge/🔬_Springer_Research-D97706?style=for-the-badge&logoColor=white)](https://link.springer.com/chapter/10.1007/978-981-16-7597-3_12)
[![Resume](https://img.shields.io/badge/📄_CV_/_Resume-059669?style=for-the-badge&logoColor=white)](https://drive.google.com/file/d/1Jrpi2roOCiKXFHH42sglymVxugXchWxX/view?usp=sharing)
[![YouTube](https://img.shields.io/badge/▶️_YouTube-DC2626?style=for-the-badge&logoColor=white)](https://www.youtube.com/channel/UCQZ7-RwAMzh902nmjGRlOtw)
[![Email](https://img.shields.io/badge/✉️_Contact-4F46E5?style=for-the-badge&logoColor=white)](mailto:jubair.ahmed.junjun@gmail.com)

</div>

---

### 🧩 Developer & Data Keys

```yaml
role:       Data Analyst @ Techmart (London, UK)
degree:     MSc Data Intelligence · B.Sc. (Hons) CSE
ai_ml:      Python · Transfer Learning · CNN-LSTM · Computer Vision · ml-algo
full_stack: React · Node.js · Express · MongoDB · PHP · Laravel · ASP.NET
core_cs:    Data Structures & Algorithms · Computer Graphics · Applied Research
vibe:       Iron Man ⚡ · Food 🍜 · Travel ✈️

name: AI Repo Spotlight

on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update-spotlight:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Generate AI spotlight from repositories
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_USER: Jubair-Ahmed-Junjun
        run: |
          python3 - <<'EOF'
          import datetime, json, os, urllib.request

          user = os.environ["GH_USER"]
          api_key = os.environ.get("OPENAI_API_KEY", "").strip()
          gh_token = os.environ.get("GITHUB_TOKEN", "").strip()

          headers = {"User-Agent": "ai-repo-spotlight"}
          if gh_token:
              headers["Authorization"] = f"Bearer {gh_token}"

          req = urllib.request.Request(
              f"https://api.github.com/users/{user}/repos?per_page=100&sort=updated",
              headers=headers
          )
          repos = json.loads(urllib.request.urlopen(req, timeout=20).read().decode())

          preferred = [
              "face-recognition-web-app",
              "ml-algo",
              "eshop-app",
              "telemedicineapp",
              "datastructure-and-algorithm",
              "ASP.NET"
          ]
          repo_map = {r["name"]: r for r in repos if not r.get("fork")}
          candidates = [repo_map[name] for name in preferred if name in repo_map]
          if not candidates:
              candidates = [r for r in repos if not r.get("fork")][:5]

          day_index = datetime.datetime.now(datetime.timezone.utc).timetuple().tm_yday
          chosen = candidates[day_index % len(candidates)] if candidates else {"name": "ml-algo", "language": "Python", "description": ""}

          repo_name = chosen.get("name", "ml-algo")
          repo_lang = chosen.get("language") or "Code"
          repo_desc = (chosen.get("description") or "").strip()

          spotlight = f"Spotlight on **`{repo_name}`** ({repo_lang}) — {repo_desc or 'exploring practical data, ML, and full-stack engineering.'}"

          if api_key:
              prompt = (
                  f"Write a single crisp, fancy GitHub README spotlight line (max 22 words, no hashtags) "
                  f"for repository '{repo_name}' (primary language: {repo_lang}, description: '{repo_desc}') "
                  f"by Jubair Ahmed Junjun (Data Analyst, MSc Data Intelligence, ML & Full-Stack developer). "
                  f"Mention `{repo_name}` in backticks."
              )
              payload = {
                  "model": "gpt-4o-mini",
                  "messages": [
                      {"role": "system", "content": "You write sharp, concise developer portfolio lines."},
                      {"role": "user", "content": prompt}
                  ],
                  "max_tokens": 70,
                  "temperature": 0.75
              }
              try:
                  ai_req = urllib.request.Request(
                      "https://api.openai.com/v1/chat/completions",
                      data=json.dumps(payload).encode(),
                      headers={
                          "Authorization": f"Bearer {api_key}",
                          "Content-Type": "application/json"
                      }
                  )
                  res = json.loads(urllib.request.urlopen(ai_req, timeout=20).read().decode())
                  msg = res["choices"][0]["message"]["content"].strip().strip('"')
                  if msg:
                      spotlight = msg
              except Exception:
                  pass

          with open("README.md", "r", encoding="utf-8") as f:
              readme = f.read()

          start_tag = "<!-- AI_SPOTLIGHT:START -->"
          end_tag = "<!-- AI_SPOTLIGHT:END -->"
          new_block = f"{start_tag}\n> ✨ **AI Repo Spotlight:** *{spotlight}*\n{end_tag}"

          if start_tag in readme and end_tag in readme:
              updated = readme.split(start_tag)[0] + new_block + readme.split(end_tag)[1]
              with open("README.md", "w", encoding="utf-8") as f:
                  f.write(updated)
          EOF

      - name: Commit AI Repo Spotlight
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git diff --quiet || (git add README.md && git commit -m "chore(ai): rotate featured repo spotlight" && git push)
