<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3500&pause=900&color=A78BFA&center=true&vCenter=true&width=780&lines=Hi%2C+I%27m+Martin;Data+science+student+at+ENSAI;Working+on+multiple+projects+to+learn+more+about+ML%2C+Agentic+and+LLMs" alt="Hi, I'm Martin, data science student at ENSAI" />
</p>

<p align="center">
  <a href="https://www.kaggle.com/martinlepadan"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://pypi.org/project/smogon-stats/"><img src="https://img.shields.io/badge/PyPI-smogon--stats-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="PyPI" /></a>
</p>

I study data science at ENSAI. Most of what I built here comes from the love of understanding what's under the hood (and also some side projects built with Claude that help me on a daily basis).

To be upfront about it: <img src="https://img.shields.io/badge/code-Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Coded with Claude Code" /> means Claude Code wrote the code, <img src="https://img.shields.io/badge/code-%E2%9C%8D%EF%B8%8F_by_hand-2F855A?style=flat-square" alt="Coded by hand" /> means I did.

## In progress

### [AI music detector](https://github.com/martinlepadan/ai-music-detector)

<img src="https://img.shields.io/badge/code-%E2%9C%8D%EF%B8%8F_by_hand-2F855A?style=flat-square" alt="Coded by hand" />

Deezer published three papers on how they spot AI-generated music. I rebuilt the three detectors from scratch
to understand them, then started messing with the songs (speeding them up, shifting the pitch, re-encoding them)
to see when they stop working.

<p align="center">
  <img src="https://raw.githubusercontent.com/martinlepadan/ai-music-detector/main/figures/speed_sweep.gif" width="640" alt="Suno v5 fingerprint while the speed goes from 0.7x to 1.4x" />
  <br/>
  <sub>The little peaks Suno v5 leaves in every song, while the speed goes from 0.7x to 1.4x.
  On a log axis they just slide over, and that's why the 2026 detector survives it.</sub>
</p>

So far: my version of the 2026 detector lands within 0.01 AUC of the paper. The 2025 one falls apart as soon as
you change the speed. And my first CNN turned out to be detecting MP3 compression, not AI. That one hurt a bit.
Next, I want to fool them in nastier ways: songs where only the vocals are AI,
and an attacker who knows exactly how the detector works.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/martinlepadan/maia">🏺 Maia</a></h3>
      <img src="https://img.shields.io/badge/code-%E2%9C%8D%EF%B8%8F_by_hand-2F855A?style=flat-square" alt="Coded by hand" /><br/>
      Debates between philosophers, where every claim has to come from their actual texts.
      Plato, Kant, Nietzsche, Simone Weil, Confucius and a few others can argue all they want,
      but they have to quote themselves, and a moderator keeps them on track.
      It's the newest thing on here, so for now I'm mostly cutting their books into pieces.
      <br/><br/>
      <img src="https://img.shields.io/badge/RAG-8B5CF6?style=flat-square" />
      <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
      <img src="https://img.shields.io/badge/just_started-F59E0B?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/martinlepadan/prefecture">🏛️ Préfecture</a></h3>
      <img src="https://img.shields.io/badge/code-%E2%9C%8D%EF%B8%8F_by_hand-2F855A?style=flat-square" alt="Coded by hand" /><br/>
      If you've ever had to deal with a French préfecture, you already get it.
      An LLM agent has to get one document out of a fake préfecture where every form needs another form,
      the opening hours make no sense, and sometimes the right move is to give up.
      Everything will run on a deterministic engine, so I'll always know what the agent should have done.
      For now it's mostly on paper: the real code is next.
      <br/><br/>
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" />
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
      <img src="https://img.shields.io/badge/not_started_yet-9CA3AF?style=flat-square" />
    </td>
  </tr>
</table>

## Finished


<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/martinlepadan/smogon-dataset">📊 Smogon usage stats</a></h3>
      <img src="https://img.shields.io/badge/code-Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Coded with Claude Code" /><br/>
      Smogon has published Pokémon Showdown usage stats every month since 2014, as a giant pile of text files.
      I turned them into clean Kaggle datasets and a small Python package, so you can load
      any format in two lines. A GitHub Action adds the new month by itself.
      <br/><br/>
      <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white" />
      <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" />
      <img src="https://img.shields.io/pypi/v/smogon-stats?style=flat-square&label=pypi" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/WandrilleDorchies/Projet2A_UbEJR">🛵 Ub'EJR Eats</a></h3>
      <img src="https://img.shields.io/badge/code-%E2%9C%8D%EF%B8%8F_by_hand-2F855A?style=flat-square" alt="Coded by hand" /><br/>
      Our second-year project, with four of us on it: a food delivery app with a side for customers,
      one for drivers and one for the admin. Payments go through Stripe and deliveries through Google Maps.
      I ended up writing a bit more than half of the commits.
      <br/><br/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
      <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" />
      <img src="https://img.shields.io/badge/Google_Maps-4285F4?style=flat-square&logo=googlemaps&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/martinlepadan/filon">🧭 Filon</a></h3>
      <img src="https://img.shields.io/badge/code-Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Coded with Claude Code" /><br/>
      I built this for my own internship search. It finds offers, turns each one into a full summary, and you sort them one at a time like on a dating app.
      Then you follow your applications on a board. It prepares drafts and interview prep, but it never sends
      anything for you. Everything stays on your computer: plain Python, no database, no account.
      <br/><br/>
      <img src="https://raw.githubusercontent.com/martinlepadan/filon/main/docs/captures/colonnes.png" width="100%" alt="Filon's application board, with the three next things to do at the top" />
      <br/>
      <img src="https://img.shields.io/badge/Python_stdlib_only-3776AB?style=flat-square&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
      <img src="https://img.shields.io/badge/runs_100%25_locally-10B981?style=flat-square" />
    </td>
  </tr>
</table>

Also around here: a [WhatsApp bot](https://github.com/sevel-labs/sevel-tech-news) that picks the week's tech news
for Sevel Labs, ENSAI's tech club,
an [Instagram coach](https://github.com/martinlepadan/llm-innovhack) built in a weekend at ParisInnov'Hack,
and a [Streamlit app](https://github.com/martinlepadan/projet_ptd) digging through F1 data.

## What I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,react,tailwind,postgres,docker,githubactions,linux,git&perline=11" alt="Python, PyTorch, scikit-learn, FastAPI, React, Tailwind, PostgreSQL, Docker, GitHub Actions, Linux, Git" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
</p>
