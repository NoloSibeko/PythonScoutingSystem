# PythonScoutingSystem

A Jupyter notebook for exploring football player statistics, identifying broad playing-style groups, comparing similar outfield players, and visualizing goal-scoring output against passing volume.

## Notebook

Start with [FootballScoutingSystem.ipynb](FootballScoutingSystem.ipynb). Run the cells from top to bottom in VS Code or Jupyter so that the data, models, and figures are created in order. Plotly charts are interactive: hover over points for player details, and use the chart controls to zoom, pan, or save an image.

## Data Sources

The notebook retrieves datasets through KaggleHub:

- [Football player dataset](https://www.kaggle.com/datasets/atakanakn/football-player-dataset-transfermarkt-whoscored): used for the football exploration and scouting analysis.
- [NBA player stats 2026](https://www.kaggle.com/datasets/nilesh2042/nba-player-stats-2026): downloaded and inspected as a separate dataset overview; the notebook does not currently build an NBA model or chart.

An internet connection is needed to retrieve the datasets. KaggleHub may require that the datasets are accessible to your Kaggle account or environment.

## What the Notebook Does

1. Loads the football CSV and inspects its dimensions, columns, summary statistics, and missing values.
2. Downloads and previews the NBA dataset, then reports its dimensions, columns, and missing values.
3. Prepares the football player data. The scouting analysis keeps outfield players with at least 450 minutes played, converts selected statistics to numeric values, fills missing feature values with their median, and standardizes the features.
4. Groups players into six exploratory K-Means clusters using age, minutes, defensive actions, goals, assists, passing, shooting, expected goals, and other performance statistics.
5. Reduces the standardized feature set to two PCA components and plots players by cluster. A later view maps those clusters to descriptive playing-style labels and adds four tactical zones. Hover details include the player, team, position, and selected statistics.
6. Computes cosine similarity between the scaled player profiles. The `find_similar_players` function searches for a player by name and returns the most similar eligible players; `max_age` can optionally restrict the results.
7. Builds an efficiency scatter plot for outfield players with at least five goals, comparing goals with total passes per game and showing an OLS trendline. Hover over a point for the player's team, position, minutes, and rating.

## Setup and Run

Use Python with Jupyter support, then install the notebook dependencies in that environment:

```bash
python -m pip install jupyter kagglehub pandas numpy scikit-learn plotly matplotlib statsmodels
```

Open the notebook and run all cells from the beginning. The notebook includes a cell that upgrades scikit-learn; restart the kernel and rerun from the top if the environment reports that a package was updated while the kernel was active.

## Interpreting the Results

- K-Means cluster numbers are machine-generated group labels, not rankings. The descriptive playing-style names and tactical zones are interpretations to help explore the plot.
- PCA axes summarize variation across many input features; they are not direct measures of a single football skill.
- The efficiency chart uses passes per game as a proxy for involvement, not a direct measurement of touches. The trendline is descriptive and does not establish cause and effect.
- Results depend on the dataset contents, the 450-minute filter, the selected features, and the clustering settings in the notebook.
