# statcast-whiff-analysis

## Project Question: 
This project plans to use a simple model to see if a "whiff" (aka a swing and a miss) can be predicted based on 4 pitch characteristics: spin, speed, movement, and location. 

## Scope: 
2026 MLB regular season (April–September), four-seam fastballs, swings only.

## Motivation: 
Understanding what kind of pitches can be thrown to increase whiff rates and therefore strikeout rates would be beneficial for pitchers so they can be more successful. 

## Data: 
- Statcast pitch-by-pitch data from Baseball Savant, pulled with pybaseball, https://baseballsavant.mlb.com/ 
- Dataset Size: 212,377 four-seam fastballs led to 103,857 swings. Overall whiff rate is 18.7%, and entries missing spin rate and/or missing speed were left out. 

## Decisions I made:
- Definitions: whiff = swinging strike or swinging strike blocked, and contact = foul, foul_tip, or hit into play, and bunts were dropped.
- All columns measured during the swing (e.g., attack_angle) were excluded to avoid leaking the outcome. 
- Only speeds with 200+ swings were plotted. 


## Next Steps: 
Compare a logistic regression model with XGBoost using cross-validation in order to see which pitch characteristics have real predictive value

## Status: 
In progress (Data collected, first findings: November 2026)

## First Findings:
![Whiff rate by pitch speed](figures/whiff_by_speed.png)

Whiff rate is flat around 13–15% below 91 mph, then increases to about 20% at 97 and 36% at 102. Since harder throwers may have better spin and movement, the model will test whether speed itself drives whiffs, or the spin and movement that often come with it. 
