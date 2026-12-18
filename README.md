# ChatGPT Reviews Analysis

Exploratory data analysis and TextBlob sentiment analysis on `chatgpt_reviews.csv` using Python in Jupyter Notebook.

## Dataset & Cleaning
- Raw records: 2,058 rows, 4 columns (`date`, `title`, `review`, `rating`)
- Cleaned unique records: 2,051 rows (0 null ratings after encoding/mojibake cleanup and deduplication)

## Key Results
- Rating distribution: 1★ (391), 2★ (115), 3★ (199), 4★ (275), 5★ (1,071)
- Sentiment split: Positive 59.29%, Neutral 30.38%, Negative 10.34%
- Visualizations included: 4-panel EDA dashboard (rating, sentiment, polarity, rating vs. polarity boxplot), monthly average polarity trend, and top positive/negative keyword bar charts.

## Takeaways
- Star ratings and polarity show occasional mismatch (outliers on 1★ and 5★).
- Negative reviews frequently mention `phone`, `number`, `account`, `version`, and `unable`, indicating login/OTP and version-specific issues to prioritize.

## Files
- `chatgpt_reviews_analysis.ipynb`
- `chatgpt_reviews.csv`
