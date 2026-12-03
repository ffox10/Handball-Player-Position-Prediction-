# Handball-Player-Position-Prediction-
Statistical modeling for sports management: Predicting handball player positions using Factor Analysis and Multinomial Logistic Regression to support scouting and roster decisions.

## 1. Introduction 
Handball is a dynamic team sport in which the role and position of each player are crucial for the team's tactical success. Each playing position (back, wing, pivot, goalkeeper) carries specific requirements in terms of technical tasks, physical abilities, and anthropometric characteristics. Therefore, this paper will analyze player distributions by position while simultaneously examining on-field performance (statistical game indicators) and anthropometric characteristics. In other words, we will integrate both dimensions, athletic performance and physical attributes, into a single analytical framework.

The aim of the analysis is to determine whether on-field performance indicators and anthropometric characteristics (height and weight) significantly influence which position a player will play.


## 2. Research Design

### Sample 
The study sample consists of 271 players who competed in the German Handball Bundesliga 1 during the 2023/24 season. Player data were collected from the league's official website (www.daikin-hbl.de). The analysis exclusively includes players of the six basic positions in handball – center back (CB), left back (LB), right back (RB), left wing (LW), right wing (RW), and pivot (P). Goalkeepers were not included in the study, as their role is specific and their statistics are incomparable to those of other positions.

### Variables

## Variable Description

| Variable | Description |
|---|---|
| Games Played | Total number of matches played by the player during the season. |
| Goals | Total number of goals scored, including both field goals and penalty goals. |
| Field Goals | Number of goals scored from open play, excluding penalty goals. |
| Penalty Goals | Number of goals scored from penalty throws (7-meter throws). |
| Missed | Total number of unsuccessful shots, including missed goal attempts. |
| Assists | Number of passes that directly resulted in a teammate scoring a goal. |
| Steals | Number of successful defensive actions in which the player gained possession by taking the ball from an opponent. |
| Blocks | Number of opponent shots blocked by the player. |
| Technical Faults | Number of technical errors committed by the player, such as faulty passes or travelling violations. |
| 2 Min Exclusion | Number of two-minute suspensions received by the player during the season. |
| Yellow Cards | Total number of yellow cards received by the player. |
| Red Cards | Total number of red cards received by the player, resulting in disqualification from the match. |
