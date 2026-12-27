<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3500&pause=900&color=A78BFA&center=true&vCenter=true&width=780&lines=Hi%2C+I%27m+Martin;Data+science+student+at+ENSAI;Working+on+multiple+projects+to+learn+more+about+ML%2C+agents+and+LLMs" alt="Hi, I'm Martin, data science student at ENSAI" />
</p>

<p align="center">
  <a href="https://www.kaggle.com/martinlepadan"><img src="badges/kaggle-header.svg" alt="Kaggle" /></a>
  <a href="https://pypi.org/project/smogon-stats/"><img src="badges/pypi-header.svg" alt="PyPI" /></a>
</p>

I study data science at ENSAI. Most of what I built here comes from the love of understanding what's under the hood (and also some side projects built with Claude that help me on a daily basis).

To be upfront about it: <img src="badges/code-claude-code.svg" alt="Coded with Claude Code" /> means Claude Code wrote the code, <img src="badges/code-by-hand.svg" alt="Coded by hand" /> means I did.

## In progress

### [AI music detector](https://github.com/martinlepadan/ai-music-detector)

<img src="badges/code-by-hand.svg" alt="Coded by hand" />

Deezer published three papers on how they spot AI-generated music. I rebuilt the three detectors from scratch to understand them, then started messing with the songs (speeding them up, shifting the pitch, re-encoding them) to see when they stop working.

<p align="center">
  <img src="https://raw.githubusercontent.com/martinlepadan/ai-music-detector/main/figures/speed_sweep.gif" width="640" alt="Suno v5 fingerprint while the speed goes from 0.7x to 1.4x" />
  <br/>
  <sub>The little peaks Suno v5 leaves in every song, while the speed goes from 0.7x to 1.4x.
  On a log axis they just slide over, and that's why the 2026 detector survives it.</sub>
</p>

So far: my version of the 2026 detector lands within 0.01 AUC of the paper. The 2025 one falls apart as soon as you change the speed. And my first CNN turned out to be detecting MP3 compression, not AI. That one hurt a bit. Next, I want to fool them in nastier ways: songs where only the vocals are AI, and an attacker who knows exactly how the detector works.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/martinlepadan/maia">🏺 Maia</a></h3>
      <img src="badges/code-by-hand.svg" alt="Coded by hand" /><br/>
      Debates between philosophers who can only say what's in their own books. Plato, Kant, Nietzsche, Simone Weil, Confucius and a few others argue all they want, every claim has to point to a passage they actually wrote, and a moderator keeps them on topic. It's the newest thing here, so for now I'm mostly cutting their books into chunks.
      <br/><br/>
      <img src="badges/rag.svg" />
      <img src="badges/hugging-face.svg" />
      <img src="badges/just-started.svg" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/martinlepadan/prefecture">🏛️ Préfecture</a></h3>
      <img src="badges/code-by-hand.svg" alt="Coded by hand" /><br/>
      If you've ever had to deal with a French préfecture, you already get it. An LLM agent has to get one document out of a fake préfecture where every form needs another form, the opening hours make no sense, and sometimes the right move is to give up. Everything will run on a deterministic engine, so I'll always know what the agent should have done. For now it's mostly on paper. The code comes next.
      <br/><br/>
      <img src="badges/langgraph.svg" />
      <img src="badges/ollama.svg" />
      <img src="badges/not-started-yet.svg" />
    </td>
  </tr>
</table>

## Finished

<table>
  <tr>
    <td colspan="3" valign="top">
      <h3><a href="https://github.com/martinlepadan/max-min-nn">🧠 max-min-nn</a></h3>
      <img src="badges/code-by-hand.svg" alt="Coded by hand" />
      <img src="badges/refactored-by-claude-code.svg" alt="Refactored with Claude Code" /><br/>
      My second-year internship: a neural network built on fuzzy logic (AND is min, OR is max), so a trained network reads as a list of if-then rules. Min and max give no useful gradient, so instead of gradient descent, training solves systems of max-min equations. The published versions didn't learn anything on my datasets, so I rebuilt the training on Sanchez's theorem. It gets 1.000 on MONK-1 and Tic-Tac-Toe, where a decision tree gets 0.92 to 0.93. On noisy real data, the tree still wins.
      <br/><br/>
      <img src="https://raw.githubusercontent.com/martinlepadan/max-min-nn/main/figures/fig_results_models.png" width="100%" alt="Cross-validated scores of V2-Δ, CART and the two published versions on five datasets" />
      <br/>
      <img src="badges/numpy.svg" />
      <img src="badges/scipy.svg" />
      <img src="badges/scikit-learn.svg" />
      <img src="badges/no-gradient-descent.svg" />
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/martinlepadan/smogon-dataset">📊 Smogon stats</a></h3>
      <img src="badges/code-claude-code.svg" alt="Coded with Claude Code" /><br/>
      Smogon has posted Pokémon Showdown usage stats every month since 2014, as piles of text files. I turned them into Kaggle datasets and a Python package, and a GitHub Action adds each new month.
      <br/><br/>
      <img src="badges/polars.svg" />
      <img src="badges/pypi-smogon-stats.svg" />
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/WandrilleDorchies/Projet2A_UbEJR">🛵 Ub'EJR Eats</a></h3>
      <img src="badges/code-by-hand.svg" alt="Coded by hand" /><br/>
      A food delivery app the four of us built for our second-year project, with Stripe and Google Maps. I wrote a bit more than half of the commits.
      <br/><br/>
      <img src="badges/fastapi.svg" />
      <img src="badges/postgresql.svg" />
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/martinlepadan/filon">🧭 Filon</a></h3>
      <img src="badges/code-claude-code.svg" alt="Coded with Claude Code" /><br/>
      I built it for my own internship search. It finds offers, you swipe through them, then you track your applications. It never sends anything for you, and everything stays on your computer.
      <br/><br/>
      <img src="badges/python-stdlib.svg" />
      <img src="badges/100-local.svg" />
    </td>
  </tr>
</table>

Also around here: a [WhatsApp bot](https://github.com/sevel-labs/sevel-tech-news) that picks the week's tech news for Sevel Labs (ENSAI's tech club), an [Instagram coach](https://github.com/martinlepadan/llm-innovhack) built in a weekend at ParisInnov'Hack, and a [Streamlit app](https://github.com/martinlepadan/projet_ptd) for digging through F1 data.

## What I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,react,tailwind,postgres,docker,githubactions,linux,git&perline=11" alt="Python, PyTorch, scikit-learn, FastAPI, React, Tailwind, PostgreSQL, Docker, GitHub Actions, Linux, Git" />
</p>
<p align="center">
  <img src="badges/polars.svg" />
  <img src="badges/hugging-face.svg" />
  <img src="badges/ollama.svg" />
  <img src="badges/uv.svg" />
  <img src="badges/streamlit.svg" />
</p>
