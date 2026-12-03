# Handball-Player-Position-Prediction-
Statistical modeling for sports management: Predicting handball player positions using Factor Analysis and Multinomial Logistic Regression to support scouting and roster decisions.

## 1. Introduction 
Handball is a dynamic team sport in which the role and position of each player are crucial for the team's tactical success. Each playing position (back, wing, pivot, goalkeeper) carries specific requirements in terms of technical tasks, physical abilities, and anthropometric characteristics. Therefore, this paper will analyze player distributions by position while simultaneously examining on-field performance (statistical game indicators) and anthropometric characteristics. In other words, we will integrate both dimensions, athletic performance and physical attributes, into a single analytical framework.

The aim of the analysis is to determine whether on-field performance indicators and anthropometric characteristics (height and weight) significantly influence which position a player will play.


## 2. Research Design

* ### Sample 
The study sample consists of 271 players who competed in the German Handball Bundesliga 1 during the 2023/24 season. Player data were collected from the league's official website (www.daikin-hbl.de). The analysis exclusively includes players of the six basic positions in handball – center back (CB), left back (LB), right back (RB), left wing (LW), right wing (RW), and pivot (P). Goalkeepers were not included in the study, as their role is specific and their statistics are incomparable to those of other positions.

* ### Variables

#### Variable Description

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

* ### Methodology

1. **Factor analysis (FA):** Due to the large number of related predictor variables, factor analysis was applied as a method for dimensionality reduction and extraction of common factors. This method allows latent factors that explain the structure of the data to be identified from a set of interrelated variables, thereby reducing the number of variables with minimal loss of information. In practice, factor (or component) analysis groups variables that are highly correlated with each other and separates those that are not, creating new composite variables of factor scores that can be used in further analyses. 
The application of factor analysis in this study served multiple purposes: (1) to reduce the predictors to a smaller number of representative factors for easier inclusion in the multinomial regression, (2) to mitigate multicollinearity among the original variables (high inter-correlation among the performance indicators could compromise the stability of the regression model), and (3) to potentially improve the fulfillment of the linearity assumption of the relationship with the logit (since factor scores, as linear combinations of variables, may have a simpler relationship to the log-odds in the logistic regression model).

3. **Multinomial Logistic Regression:** To determine the established objectives regarding differences among players of different positions and to predict positional affiliation based on a combination of performance and anthropometric indicators, multinomial logistic regression was applied. This statistical method is a generalization of binary logistic regression to cases where the dependent variable has more than two categories. In our case, the dependent variable “player position” has six categories, so multinomial regression is an adequate choice; it allows for modeling the probability of belonging to each of the six outcomes (positions) depending on the value of the predictors.


## 3. Results

**1.**  ### Descriptive statistics
* #### Table 1. Distribution of Players by Playing Position

| Position | N | % |
|---|---:|---:|
| CB | 45 | 16.61% |
| LB | 54 | 19.93% |
| RB | 36 | 13.28% |
| LW | 52 | 19.19% |
| RW | 42 | 15.50% |
| P | 42 | 15.50% |
| **Total** | **271** | **100.00%** |

As shown in Table 1, the largest number of players come from the left back position (n = 54; 19.93%) and the left wing (n = 52; 19.19%), while the fewest players are in the right back position (n = 36; 13.28%). The remaining positions are represented in roughly equal proportions: center back (n = 45; 16.61%), right wing (n = 42; 15.50%), and pivot (n = 42; 15.50%).


* #### Table 2. Descriptive Statistics of Quantitative Variables

| Variable | Mean | Standard Deviation | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Goals | 52.42 | 41.38 | 0 | 179 |
| Missed | 31.15 | 27.41 | 0 | 139 |
| Assists | 48.18 | 36.41 | 0 | 170 |
| Field Goals | 4.24 | 13.89 | 0 | 92 |
| Penalty Goals | 19.72 | 24.66 | 0 | 127 |
| Technical Faults | 17.33 | 17.33 | 0 | 85 |
| Steals | 3.18 | 3.64 | 0 | 17 |
| Blocks | 2.71 | 4.65 | 0 | 24 |
| Yellow Cards | 0.79 | 1.58 | 0 | 13 |
| 2 Min Exclusion | 5.62 | 6.18 | 0 | 38 |
| Red Cards | 0.24 | 0.62 | 0 | 4 |

Table 2 shows the basic measures for all analyzed indicators in a sample of 271 players. The offensive performance shows a wide range: an average of 52.42 goals and 48.18 assists were recorded, along with 31.15 misses. The Penalty Goals variable averages 19.72. The values for Field Goals (4.24, SD = 13.89; 0-92) and Technical Faults (17.33, SD = 17.33; 0-85) also indicate pronounced variability in attacking tasks and technical faults.

Overall, the large ranges and relatively high standard deviations relative to the means confirm the variability in player performance. Such a data structure justifies the application of factor analysis to reduce and group the related variables.


* #### Table 3. Distribution of Performance Indicators by Playing Position

| Variable | CB | LB | LW | P | RB | RW |
|---|---:|---:|---:|---:|---:|---:|
| Goals | 2450 | 2721 | 2181 | 2163 | 2661 | 2031 |
| Missed | 1655 | 2215 | 902 | 805 | 1992 | 873 |
| Field Goals | 2376 | 2685 | 1632 | 2160 | 2502 | 1703 |
| Penalty Goals | 74 | 36 | 549 | 3 | 159 | 328 |
| Assists | 1761 | 1556 | 150 | 237 | 1478 | 162 |
| Technical Faults | 1323 | 1277 | 180 | 559 | 1156 | 202 |
| Blocks | 83 | 223 | 22 | 328 | 76 | 3 |
| Steals | 124 | 178 | 160 | 121 | 116 | 164 |
| Yellow Cards | 37 | 41 | 12 | 96 | 25 | 4 |
| 2 Min Exclusion | 200 | 347 | 134 | 500 | 256 | 86 |
| Red Cards | 13 | 14 | 7 | 22 | 5 | 3 |

Table 3 shows the total number of performances achieved by variables and player positions, providing an overview of the overall distribution of performance in the sample of handball players. It consolidates key performance indicators, including offensive (goals, assists, successful shots), defensive (blocks, steals, ejections), and technical-tactical indicators (technical fouls, yellow/ red cards, penalties), arranged by player position (CB, LB, LW, P, RB, RW). This table is significant because it provides insight into the overall contribution of each position to different segments of the game, which serves as the basis for a later analysis of the variations and patterns that differentiate the positions.

2. ### Factor analysis

#### Table 4. Communalities

| Variable | Extraction |
|---|---:|
| Games Played | 0.498 |
| Goals | 0.929 |
| Missed | 0.908 |
| Field Goals | 0.879 |
| Penalty Goals | 0.792 |
| Assists | 0.849 |
| Technical Faults | 0.885 |
| Steals | 0.633 |
| Blocks | 0.754 |
| Yellow Cards | 0.619 |
| 2 Min Exclusion | 0.805 |
| Red Cards | 0.586 |
| Height | 0.878 |
| Weight | 0.873 |

Table 4 shows the communality values for each of the analyzed variables, which represents the amount of variance that the common factors were able to capture from the original variables. The higher the communality value, the better the variable is explained by the factors identified during the analysis. Overall, most variables show satisfactory communality values (above 0.6), confirming that the factors adequately explained the data structure. These results provide a basis for interpreting the latent dimensions underlying the observed sports performance and behavior.

#### Table 5. Total Variance Explained

| Component | Initial Eigenvalues (Total) | Variance Explained Before Rotation (%) | Cumulative Variance (%) | Variance Explained After Rotation (%) |
|---|---:|---:|---:|---:|
| 1 | 5.193 | 37.093% | 37.093% | 29.443% |
| 2 | 2.965 | 21.181% | 58.275% | 20.743% |
| 3 | 1.727 | 12.337% | 70.612% | 13.854% |
| 4 | 1.002 | 7.157% | 77.769% | 13.730% |

Table 7 shows the initial values of the eigenvalues and the corresponding percentages of variance explained. Based on Kaiser's criterion (retaining components with eigenvalue > 1), four components were extracted, which together explain 77.77% of the total variance in the data. After rotation, the percentage of explained variance has a different distribution. Accordingly, the first component accounted for 29.443% of the variance, the second 20.743%, the third 13.854%, and the fourth 13.730%. After rotation, the distribution of variance is fairly balanced, with no factor clearly dominating.

#### Table 6. Rotated Component Matrix (Varimax Rotation)

| Variable | Component 1 | Component 2 | Component 3 | Component 4 |
|---|---:|---:|---:|---:|
| Technical Faults | 0.927 |  |  |  |
| Assists | 0.912 |  |  |  |
| Missed | 0.908 |  |  |  |
| Field Goals | 0.843 |  |  |  |
| Goals | 0.740 |  |  |  |
| Games Played | 0.463 |  |  |  |
| 2 Min Exclusion |  | 0.842 |  |  |
| Blocks |  | 0.783 |  |  |
| Yellow Cards |  | 0.770 |  |  |
| Red Cards |  | 0.765 |  |  |
| Penalty Goals |  |  | 0.868 |  |
| Steals |  |  | 0.684 |  |
| Height |  |  |  | 0.908 |
| Weight |  |  |  | 0.900 |

* **The first component** includes variables related to offensive performance: Technical Faults (0.927), Assists (0.912), Missed (0.908), Field Goals (0.843) and Goals (0.740), which indicate a dimension of offensive volume and technical-tactical engagement.
* **The second component** groups variables 2 Min Exclusion (0.842), Blocks (0.783), Yellow Cards (0.770), and Red Cards (0.765), which are indicators of defensive aggression and fouls.
* **The third component** is specific as it includes Penalty Goals (0.868), which represents special situations (executing penalties).
* **The fourth component** groups Height (0.908) and Weight (0.900), which clearly represents a dimension of anthropometric characteristics.
 
