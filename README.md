# Egypt Used Cars: What Drives the Asking Price?

A pandas analysis of **19,503 used car listings** from the Egyptian market (scraped from Hatla2ee, 2026 snapshot). One question: **what do sellers ask for a car, and which attributes go with a higher asking price?**

**The short answer.** Half the market asks **700,000 EGP** or less. Age is the strongest signal, but the obvious way of showing it is misleading: the price looks like it halves at four years old, because the newest used cars in the data are mostly premium brands. Compare each brand with itself and a 16-year-old car asks **17-29%** of what the same brand asks nearly new. Manual cars look far cheaper than automatic ones, but the real difference is that the average manual car in this data is **18 years old** and the average automatic is **5**.

## The question

A buyer and a seller need the same thing: a sense of what moves the asking price in the Egyptian used car market. This project takes one public snapshot of listings and tests five candidates - age, brand, gearbox, fuel type and mileage - instead of describing the market in general terms.

## The data

- **Source:** the public dataset [`newtob/used-car-listings-dataset-from-hatla2ee2026`](https://huggingface.co/datasets/newtob/used-car-listings-dataset-from-hatla2ee2026) on Hugging Face, scraped from the Egyptian marketplace [Hatla2ee](https://www.hatla2ee.com/). The three files in the dataset (train, validation, test) are listings from the same scrape, so they are joined into one table here.
- **What one row is:** one car listing - brand, model, model year, reported mileage, fuel type, gearbox, asking price, and a short description.
- **Size:** 19,503 listings, 8 columns, collected in 2026. Model years run from 1966 to 2026.
- **Licence:** the uploader states **no licence**. It is used here for learning and portfolio work only; it is not redistributed as a dataset of my own.
- **Snapshot, not a time series:** the listings were collected once, so nothing here shows how prices moved month to month.

## Cleaning: 19,503 listings in, 19,229 out

Both the price and the mileage arrive as text (`"530,000 EGP"`, `"122,000 KM"`), so they are converted to numbers first. Five rules then remove listings that cannot be real, each for a reason:

| Rule | Why | Removed |
| --- | --- | --- |
| No model year | Cannot be compared with the rest | 1 |
| Price 30,000 EGP or less, or above 20 million | The cheap ones are placeholders (several brand-new luxury cars sit at exactly 20,000 EGP); the expensive ones are typos with extra digits | 43 |
| Mileage above 500,000 km | Not believable for a car being sold | 92 |
| Model year outside 1960-2027 | Keeps real cars, drops impossible dates | 0 |
| Same car listed twice | The three source files overlap | 138 |

That leaves **19,229 listings (98.6%)**. A missing fuel type is not an error, so those 144 rows stay and are marked `Not stated`.

## Findings

### 1. The market in one line

Median asking price **700,000 EGP**, average **1,209,564 EGP** - the average sits far above the median because of a long luxury tail. 95% of listings ask 4 million EGP or less. There are **121 brands** and **963 models**, and **81.3%** of listings are automatic.

![Asking price distribution](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/11-01_price_distribution.png)

### 2. Age looks like a cliff, and the cliff is a trap

Median asking price by age falls from **1,650,000 EGP** for a 0-2 year old car to **280,000 EGP** for a car of 16 years or more. But the line is not smooth: it steps down at four years old, from 1,755,000 to 850,000 EGP in a single year. A car does not lose half its value in one year.

What changes is *what is for sale*. Share of listings that are Mercedes, BMW or Audi:

| Car age | 1 year | 2 years | 3 years | 4 years | 5 years |
| --- | --- | --- | --- | --- | --- |
| Premium share | 17% | 23% | 33% | 12% | 11% |

![Asking price by age](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/12-02_price_by_age_naive.png)

### 3. Brand against itself: how much value a car keeps

Setting each brand's own 0-2 year old median price to 100, a 16+ year old car asks:

| Brand | 3-5 yrs | 6-10 yrs | 11-15 yrs | 16+ yrs |
| --- | --- | --- | --- | --- |
| BMW | 92 | 51 | 31 | 19 |
| Hyundai | 82 | 65 | 41 | 29 |
| Kia | 60 | 42 | 32 | 18 |
| Mercedes | 67 | 51 | 28 | 17 |
| Toyota | 69 | 58 | 45 | 28 |

The luxury brands hold their price best in the first years (BMW at 92 after 3-5 years) and lose the most over the long run (Mercedes 17, BMW 19 after 16+ years), while the mass-market brands lose more early and flatten out later (Hyundai 29, Toyota 28). Kia drops fastest in the early years of any brand here, to 60 within 3-5 years.

![Brand depreciation](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/13-03_brand_depreciation.png)

### 4. What the market is made of

Hyundai is the most listed brand (1,707 listings, median **610,000 EGP**) and Mercedes is second (1,655 listings, median **2,850,000 EGP**): the most common brand and the most expensive common brand are neighbours in volume. Fiat is the cheapest of the top 12 (673 listings, median **220,000 EGP**).

![Top brands](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/19-04_top_brands.png)

### 5. Gearbox: the gap is mostly age

Automatic cars ask a median **850,000 EGP** against **250,000 EGP** for manual ones. That is a 3.4x gap, and it is not evidence that the gearbox creates it: the median automatic listing is **5 years old** and the median manual listing is **18 years old**. In this data, "manual" mostly means "old car".

![Transmission](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/10-05_transmission.png)

### 6. Fuel: electric and hybrid are a small, new, expensive slice

Electric cars ask a median **2,250,000 EGP** and hybrids **2,300,000 EGP**, against **700,000 EGP** for petrol. But there are only 303 electric and 199 hybrid listings, and their median age is 1 and 3 years, so this is a young-cars comparison more than a fuel comparison.

![Fuel type](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/20-06_fuel_type.png)

### 7. Mileage: a real gradient with a broken first bar

Median asking price falls steadily with reported mileage: **1,450,000 EGP** for 1-50k km, **800,000** for 50-100k, **660,000** for 100-150k, **525,000** for 150-200k and **390,000** above 200k km. The `0 km` bar (5,038 listings, 26% of the market) cannot be read as "new cars": many old listings simply leave the field empty.

![Mileage](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/21-07_mileage.png)

## What I would do next

- **Add governorate and engine size.** Both change price a lot and neither is in this snapshot.
- **Compare a model with itself** (a 2015 Elantra against a 2020 Elantra) so brand, age and segment stop mixing.
- **Model the price.** The cleaned table is ready for a first regression, and the residuals would show which listings are priced above or below their own market.
- **Collect the same listings monthly** to turn a snapshot into a trend.

## Files

| File | What it is |
| --- | --- |
| [`egypt_used_cars_analysis.ipynb`](egypt_used_cars_analysis.ipynb) | The analysis, cell by cell, with comments and printed results |
| [`data/egypt_used_cars_raw.csv`](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/22-egypt_used_cars_raw.csv) | The raw listings, exactly as downloaded (release asset, 1.5 MB) |
| [`data/egypt_used_cars_clean.csv`](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/download/v1.0/23-egypt_used_cars_clean.csv) | The cleaned table the findings are based on (release asset, 1.7 MB) |
| [`charts/`](https://github.com/roaaashraf77/Egypt-Used-Cars-Analysis/releases/tag/v1.0) | The seven charts as PNG files (release assets) |

GitHub added a number in front of each file name when the files were attached to the release, so a download link reads `11-01_price_distribution.png`; the links above point at the right file.

The notebook downloads the raw data from Hugging Face if the local copy is missing, so it can be run from a clean checkout.

## Tools

Python: pandas for the cleaning and the summary tables, matplotlib for the charts. No other libraries.

## What this data cannot tell you

- **Asking prices are not sale prices.** Every number is what a seller hoped to get; the agreed price is not in the data.
- **One marketplace, one moment.** Hatla2ee in 2026 is not the whole Egyptian market, and there is no history.
- **The mix changes with age**, which is why each brand is compared with itself.
- **Reported mileage is unreliable** (26% of listings report `0 km`), and there is no condition grade, engine size or location.
- **No stated licence**, so the dataset is referenced, not republished as my own.
