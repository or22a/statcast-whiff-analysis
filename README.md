# statcast-whiff-analysis

Project Question: This project plans to use a simple model to see if a "whiff" (aka a swing and a miss) can be predicted based on 4 pitch characteristics: spin, speed, movement, and location. 

Scope: 2026 MLB regular season, four-seam fastballs, swings only.

Motivation: Understanding what kind of pitches can be thrown to increase whiff rates and therefore strikeout rates would be beneficial for pitchers so they can be more successful. 

Data: Statcast pitch-by-pitch data from Baseball Savant, pulled with pybaseball, https://baseballsavant.mlb.com/ 

Plan: compare a logistic regression model with XGBoost using cross-validation in order to see which pitch characteristics have real predictive value

Status: In progress (Data collection, November 2026)
