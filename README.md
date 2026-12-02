# What makes a hit video game?

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/Jtshieh/video-games-dashboard/HEAD?urlpath=voila%2Frender%2Fvideo-games-dashboard.ipynb)

An interactive Voilà dashboard on video game sales, platforms, regions and reviews from 1995 to 2015, built for DS 2023 (Communicating with Data) at the University of Virginia.

Click the badge to open the dashboard. The first launch after an update can take a few minutes while Binder builds the environment.

## Data

[Video Game Sales with Ratings](https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings) by Rush Kirubi on Kaggle: VGChartz sales estimates joined with Metacritic scores, collected December 22, 2016. The CSV is in `data/`.

## Run locally

```bash
pip install -r requirements.txt
voila video-games-dashboard.ipynb
```
