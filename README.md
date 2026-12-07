
<!-- Animated Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=220&section=header&text=Ayushi%20Korde&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=AI%2FML%20Developer%20%7C%20Software%20Engineer&descSize=18&descAlignY=55" width="100%"/>
</p>

<!-- Typing Animation -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=650&lines=AI%2FML+Enthusiast;Python+Developer;Building+Intelligent+Applications;Learning+%7C+Building+%7C+Growing" />
</p>

<h3 align="center">👩‍💻 About Me</h3>

<p align="center">
  Final-year AI/ML engineering student passionate about
  <br/>
  Artificial Intelligence, Machine Learning, and Software Development.
  <br/><br/>
  I enjoy building practical projects, exploring new technologies,
  <br/>
  and turning ideas into intelligent applications.
  <br/><br/>
  🚀 Currently building AI-powered projects
  <br/>
  🌱 Learning AI Engineering, NLP, and Full-Stack Development
  <br/>
  🎯 Focused on becoming a better engineer every day
</p>

---

<h3 align="center">⚡ Tech Stack</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,java,html,css,js,react,nodejs,express,mongodb,mysql,fastapi,git,github,vscode&theme=dark&perline=7" />
</p>

---

<h3 align="center">🚀 Featured Projects</h3>

<table align="center">
<tr>
<td width="50%">

### 🤖 AI Product Assistant

AI-powered product assistant that analyzes customer feedback and helps generate product insights, requirements, and planning information.

**Tech:** Python, CrewAI, Gemini, FastAPI, React

[View Project](https://github.com/Ayushikor/Infosys_Springboard_AI-Driven-Product-Assistant)

</td>
<td width="50%">

### 🍽️ DineSplit

A dinner bill splitting application designed to make sharing expenses easier.

**Tech:** Web Development

[View Project](https://github.com/Ayushikor/DineSplit---Dinner-Bill-Splitter)

</td>
</tr>
</table>

---

<h3 align="center">📊 GitHub Dashboard</h3>

<p align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=Ayushikor&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img width="49%" src="https://streak-stats.demolab.com?user=Ayushikor&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img width="70%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ayushikor&layout=compact&theme=tokyonight&hide_border=true" />
</p>

---


name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake Animation
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: Ayushikor
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Publish Snake Animation
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
          publish_branch: output


---

<h3 align="center">🌐 Connect With Me</h3>

<p align="center">
  <a href="https://github.com/Ayushikor">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Ayushikor&style=flat-square&color=blueviolet" alt="Profile Views"/>
</p>

<h4 align="center">✨ Learning something new. Building something meaningful. ✨</h4>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=100&section=footer" width="100%"/>
</p>
