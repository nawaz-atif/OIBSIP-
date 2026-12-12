# Unveiling the Android App Market

An end-to-end analysis of Google Play Store app listings and translated user
reviews. The notebook combines careful data validation, app-market and pricing
analysis, VADER sentiment scoring, category-level insights, and an interactive
Plotly dashboard.

## Business questions

- Which app categories have the most distinct apps, and which may be most
  competitive?
- How do valid ratings vary by category and sample size?
- What relationship is visible between app size and approximate installs?
- How do free and paid listings differ in this dataset?
- What does a clearly labeled price-times-installs revenue proxy suggest?
- What sentiment appears in the translated reviews, overall and by category?
- What evidence-based launch recommendations follow from these observations?

## Dataset sources

This project uses the two user-supplied Google Play Store CSV files commonly
distributed with the [Google Play Store Apps dataset on
Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps):

1. `googleplaystore.csv`: app listing metadata, including `App`, `Category`,
   `Rating`, `Reviews`, `Size`, `Installs`, `Type`, `Price`, and update/version
   fields.
2. `googleplaystore_user_reviews.csv`: review-level observations with
   `Translated_Review`, source sentiment labels, polarity, and subjectivity.

The supplied source archive includes a CC BY 3.0 notice. Review its attribution
terms when redistributing the underlying data. The raw CSVs are retained locally
for notebook execution and excluded from Git; they are not modified by the
analysis.

## Project structure

```text
Level_2_Task_4_Google_Play_Store_Analysis/
├── data/
│   ├── googleplaystore.csv                 # local input; git-ignored
│   ├── googleplaystore_user_reviews.csv    # local input; git-ignored
│   └── .gitkeep
├── notebooks/
│   └── Google_Play_Store_Analysis.ipynb
├── output/
│   ├── category_distribution.png
│   ├── ratings_distribution.png
│   ├── average_rating_by_category.png
│   ├── app_size_vs_installs.png
│   ├── free_vs_paid.png
│   ├── paid_app_price_distribution.png
│   ├── estimated_revenue_by_category.png
│   ├── sentiment_distribution.png
│   ├── sentiment_by_category.png
│   ├── interactive_category_analysis.html
│   ├── cleaned_playstore_apps.csv
│   ├── cleaned_playstore_reviews.csv
│   └── category_sentiment_summary.csv
├── .gitignore
├── README.md
└── requirements.txt
```

The HTML dashboard embeds Plotly JavaScript and opens locally without relying
on a CDN. The three cleaned CSVs are optional notebook outputs; they do not
replace the original inputs.

## Technologies

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, NLTK VADER,
scikit-learn, and Jupyter Notebook.

## Setup and run

From the project directory:

```bash
python -m venv .venv
```

macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open `notebooks/Google_Play_Store_Analysis.ipynb` and run every cell in order.
The notebook searches the current directory and its parents for both files
under `data/`. The VADER lexicon is checked at runtime and downloaded with
NLTK if it is missing; this requires HTTPS access to the official NLTK data
repository. If that download is blocked, the notebook stops with an explicit
message rather than silently switching sentiment tools.

## Cleaning and analysis methodology

### Apps

- Preserve the original DataFrame and work on a copy.
- Detect the one structurally shifted row using its invalid category token,
  out-of-range rating, and unparseable install value; exclude it instead of
  guessing how its columns should be realigned.
- Remove exact duplicate listing rows. For repeated normalized app names,
  report category conflicts and choose a deterministic canonical listing:
  latest parsed update date, then highest review count, then source order.
- Keep missing ratings missing. Ratings outside 1–5 are not used as valid
  ratings.
- Convert `K` sizes to MB by dividing by 1,024; retain `M` sizes as MB and
  treat `Varies with device` as unavailable.
- Parse review counts and install strings numerically. A source value such as
  `10,000+` is approximate, so the parsed value is not an exact install count.
- Parse prices, standardize Free/Paid, infer the single missing type from its
  zero price, and report any remaining price/type mismatch.
- Parse update dates and derive `Updated_Year`.

The cleaned app export is a canonical one-row-per-normalized-app catalog,
suitable for category counts and review matching. It is not a claim that every
source listing is a unique current Play Store app.

### Reviews and sentiment

- Preserve `Translated_Review`; create a separate text field that only trims
  and collapses whitespace.
- Exclude empty/missing review text from scoring and remove exact duplicates
  among usable review records. Retain the source sentiment, polarity, and
  subjectivity for comparison.
- Score review text using NLTK's VADER compound score:
  Positive ≥ 0.05, Negative ≤ -0.05, Neutral otherwise. Negations remain in
  the text.
- Normalize app names and join to the canonical app lookup with a validated
  many-to-one merge. Unmatched review records remain in overall sentiment
  totals but are excluded from category-level comparisons.
- Require at least 30 matched reviews before ranking sentiment categories.
  The original sentiment labels are compared with VADER as a reference only,
  not treated as unquestionable ground truth.

### Revenue proxy

The notebook calculates `Price_Numeric * Installs_Numeric` and sums it by
category as an **illustrative gross purchase-revenue proxy**. It is not actual
developer revenue: install bands are rounded and approximate, and the formula
does not account for refunds, taxes, Play Store fees, subscriptions, ads,
in-app purchases, or revenue sharing. The data is an old scraped snapshot, so
the result should not be used as a current market forecast.

## Findings from the inspected data

The supplied files contain 10,841 app-listing rows and 64,295 review rows.
After cleaning, the canonical catalog contains **9,638 distinct normalized
app names**; the review analysis contains **29,692 usable, unique review
records**. The app snapshot's `Last Updated` values span May 2010 through
August 2018.

- **Category distribution:** FAMILY has 1,870 canonical app names (19.40%),
  followed by GAME (944) and TOOLS (826). These counts suggest listing
  competition, not profitability by themselves.
- **Ratings:** Among categories with at least 30 rated apps, EVENTS has the
  highest mean rating at **4.436** (45 rated apps), followed by ART_AND_DESIGN
  at 4.359 (59) and EDUCATION at 4.355 (106). EVENTS' sample is comparatively
  small, so the mean should be interpreted with that context.
- **Size and installs:** the Spearman correlation between size and
  `log1p(installs)` is **0.311** for apps with both values. This is a
  descriptive positive association, not evidence that size causes installs.
- **Free and paid:** 8,887 apps (92.21%) are classified as free and 751 as
  paid. Paid prices have a mean of **$13.01** and median of **$2.99**; observed
  prices up to $400 make the median a more representative typical-price
  summary than the mean. Free apps may earn through channels not recorded here.
- **Gross purchase-revenue proxy:** FAMILY ranks first at approximately
  **$115.7 million**, followed by GAME at $40.7 million and FINANCE at
  $23.7 million under the simple formula. These are not verified earnings.
- **Overall review sentiment:** VADER labels **67.79%** of scored reviews
  Positive, **19.71%** Negative, and **12.50%** Neutral. This describes the
  cleaned, translated review sample only.
- **Sentiment by category:** among categories with at least 30 matched
  reviews, COMICS has the highest positive share (**86.67%**, 45 reviews);
  SOCIAL has the highest negative share (**31.62%**, 661 reviews). The Comics
  sample is small, and sentiment is not a substitute for reading feedback.
- **Join coverage:** 28,250 cleaned reviews match an app category; 1,442
  remain unmatched. The merge preserves the 29,692 review rows and does not
  multiply them.
- **Source-label comparison:** VADER agrees with the supplied sentiment labels
  on **76.1%** of comparable rows in this run. The source labels may use a
  different method, so this is agreement rather than validated accuracy.

## Three developer recommendations

1. **Differentiate before entering the largest category.** FAMILY has 1,870
   canonical apps (19.40% of the catalog) and the largest gross
   purchase-revenue proxy ($115.7 million). That indicates both competition
   and recorded paid-install activity, not guaranteed profit. Validate a
   specific user need and competitor gap before committing to a broad category.
2. **Experiment with pricing.** 92.21% of canonical apps are free, while paid
   apps have a $2.99 median listed price. Test a free/freemium offer against a
   clearly differentiated paid tier and measure willingness to pay separately
   from advertising or in-app purchases.
3. **Investigate negative feedback before choosing product fixes.** SOCIAL has
   the highest negative VADER share among eligible categories (31.62% of 661
   matched reviews). Read and cluster those comments, validate a specific
   improvement with users, then monitor review changes after release.

## Limitations

- The dataset is historical, scraped, and only reflects records in the supplied
  files; it is not representative of the current Google Play Store.
- Install values are rounded bands and are not exact counts.
- Repeated app names can represent listing/version changes; canonicalization
  makes counts reproducible but may not represent every historical listing.
- Ratings and sentiment summaries can be affected by sample size, selection,
  translation, and review behavior.
- VADER is a general-purpose lexicon-based method; sarcasm, context, and
  translation can affect scores. Source sentiment labels are not treated as
  ground truth.
- The price-times-installs proxy is not realized revenue and should not be
  interpreted as a financial forecast.
- Correlation is descriptive and does not establish cause and effect.
