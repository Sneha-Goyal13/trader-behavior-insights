# Trader Behavior Insights

### Project Overview



This project explores the relationship between Bitcoin market sentiment (Fear \& Greed Index) and trader performance (Hyperliquid historical data). The goal is to uncover hidden patterns in how traders behave under different sentiment regimes and generate insights that can guide smarter trading strategies.



### Key objectives:



* Clean and preprocess historical trade data and sentiment data
* Aggregate trader performance metrics at the daily level
* Merge with daily sentiment classifications
* Perform exploratory data analysis (EDA) with visualizations
* Conduct statistical tests to assess differences in trader outcomes across sentiment categories
* Summarize findings in a concise report with actionable insights



### Repository Structure

ds\_<sneha>/

├── notebook\_1.ipynb          # Main analysis notebook (Colab)

├── csv\_files/

│   ├── daily\_agg.csv         # Daily aggregated trader performance

│   └── daily\_with\_sentiment.csv  # Merged dataset with sentiment

├── outputs/

│   ├── pnl\_boxplot.png       # Example visualization

│   ├── winrate\_barplot.png   # Example visualization

│   └── rolling\_pnl.png       # Example visualization

├── ds\_report.pdf             # Summary report with insights \& visuals

└── README.md                 # Project documentation



### Datasets



###### **Fear \& Greed Index**



**Columns**: date, classification (Fear/Greed/Extreme/Neutral), value (numeric score)



**Frequency**: Daily sentiment values



###### **Hyperliquid Historical Trades**



**Columns include**: Account, Coin, Execution Price, Size USD, Closed PnL, Side, Start Position, Timestamp IST, etc.



**Frequency**: Trade-level (aggregated to daily level for analysis)



### Preprocessing Steps



* Converted timestamps to datetime and aligned both datasets by date
* Used Size USD as notional trade value



**Derived features:**

1. Win indicator (is\_win)
2. PnL sign (win/loss/zero)
3. Leverage bucket (based on Start Position)



* Aggregated daily metrics: total PnL, average leverage, number of trades, win rate, and total volume
* Merged trader performance with sentiment classification



### Analysis Performed



* Exploratory Analysis: Rolling PnL, boxplots, win rate barplots
* Statistical Testing: T-tests comparing Fear vs Greed (PnL and win rate)
* Category-level Analysis: Differences across Extreme Fear, Fear, Neutral, Greed, Extreme Greed
* Visualizations: Charts to illustrate trends and distributions



### How to Run



* Open the notebook in Google Colab: \[Colab Link Here]
* Run all cells top to bottom (data loading, cleaning, EDA, analysis).
* Outputs (CSV + plots) will be saved into the csv\_files/ and outputs/ directories.
