# What makes a hit video game?

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Jtshieh/video-games-dashboard/HEAD?urlpath=voila%2Frender%2Fvideo-games-dashboard.ipynb)

An interactive Voilà dashboard on video game sales, platforms, regions and reviews from 1995 to 2015, built for DS 2023 (Communicating with Data) at the University of Virginia.

**[Open the live dashboard on Binder](https://mybinder.org/v2/gh/Jtshieh/video-games-dashboard/HEAD?urlpath=voila%2Frender%2Fvideo-games-dashboard.ipynb)**. The first launch after an update can take a few minutes while Binder builds the environment.

To use it without Binder, download [`video-games-dashboard.html`](video-games-dashboard.html) and open it in any browser. It has the same charts and controls and needs no internet connection or Python.

## What the dashboard answers

Each question has its own tab. A release-years setting at the top applies to every tab.

1. **When do platform sales peak?** Sales of each platform's new releases by year, lined up by calendar year or by years since launch.
2. **How do regional genre sales differ?** Each region's genre mix, copies by genre, and which genres each region buys more of than the world as a whole.
3. **Do critic scores relate to sales?** Copies sold by critic-score band, the correlation with sales, and how concentrated sales are.
4. **Where do critics and players disagree?** Critic against user scores for each release, and the gap over time for best sellers and other games.
5. **Which publishers lead and specialize?** The top publishers by genre and region, and each publisher's mix of genres or platform families.

## Data

[Video Game Sales with Ratings](https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings) by Rush Kirubi on Kaggle: VGChartz sales estimates joined with Metacritic scores, collected December 22, 2016. The CSV is in `data/`.

## Run locally

```bash
pip install -r requirements.txt
voila video-games-dashboard.ipynb
```
