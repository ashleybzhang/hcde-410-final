# Airbnb: Do Listing Ratings Reflect Guest Experiences?

HCDE 410 — Final Research Project

## Project Overview

This project explores whether numerical ratings fully reflect guest experiences among highly rated Airbnb listings in Seattle. Through an analysis of written guest reviews, this study identifies common complaint types, examines recurring complaints and variations among similarly rated listings, and investigates aspects of guest experiences that numerical ratings may not fully capture.

The goal is to better understand how written reviews can complement numerical ratings and how Airbnb could improve the presentation of review information to support more informed booking decisions.

## Data Source and Availability

This project uses publicly available data from [Inside Airbnb](https://insideairbnb.com/get-the-data/), an independent project that collects and publishes Airbnb listing and review information.

Two datasets from the September 20, 2026, Seattle collection were used:

- `listings.csv` — Detailed listing information, including overall and category-specific ratings.
- `reviews.csv` — Written guest reviews, review dates, and associated listing IDs.

**Data download date:** [Insert actual download date]

The datasets are available under the [Creative Commons Attribution 4.0 International (CC BY 4.0) license](https://creativecommons.org/licenses/by/4.0/).

The raw datasets are not included in this repository due to their size and privacy considerations associated with individual guest reviews. They can be obtained directly from Inside Airbnb and are excluded from version control through the `.gitignore` file.

## How to Run

1. Clone or download this repository.
2. Visit [Inside Airbnb](https://insideairbnb.com/get-the-data/) and locate the September 20, 2026, Seattle dataset.
3. Download the detailed `listings.csv.gz` and `reviews.csv.gz` files.
4. Extract both files and place `listings.csv` and `reviews.csv` in the same directory as `proposal.ipynb`.
5. Install the required Python packages:

   `pip install pandas numpy matplotlib langdetect jupyter`

6. Open [proposal.ipynb](proposal.ipynb) in Jupyter Notebook or JupyterLab.
7. Restart the kernel and run all cells sequentially from top to bottom.

Note: Language detection may take several minutes due to the size of the review dataset.

## Key Findings

The final analysis includes 240,834 English-language reviews across 4,860 highly rated Airbnb listings.

- Noise, cleanliness, and service-related concerns are the most common detected complaint types.
- Similarly rated listings vary considerably in detected complaint rates.
- Written reviews highlight guest concerns that are not directly addressed by numerical rating categories.

The complete methodology, findings, visualizations, limitations, and design implications are available in [proposal.ipynb](proposal.ipynb).

## License

The original project code is available under the [MIT License](LICENSE). The source datasets remain subject to Inside Airbnb's CC BY 4.0 license.

## AI Use

OpenAI's ChatGPT was used to assist with code development, debugging, methodology refinement, interpretation of results, research organization, and writing refinement. AI-generated suggestions were reviewed and adapted throughout the research process.

Further details are provided in the AI Use Disclosure section of the research notebook.