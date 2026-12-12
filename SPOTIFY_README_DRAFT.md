# Spotify Streaming Performance: A Global Artist and Genre Analysis

A Power BI dashboard analyzing global streaming performance across **500 artists**, **8.39M total streams**, **23 genres**, and **43 countries**, built to answer one question the total-streams leaderboard doesn't answer on its own: who is actually driving that volume, and where is it really coming from.

## Table of Contents
- [Overview](#overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Dashboard Pages](#dashboard-pages)
- [Key Insights](#key-insights)
- [Sample DAX Measures](#sample-dax-measures)
- [Data Quality Notes and Limitations](#data-quality-notes-and-limitations)
- [Repository Structure](#repository-structure)
- [Links](#links)
- [Author](#author)

## Overview
This project analyzes a global Spotify streaming dataset covering **500 artists**, **8.39M total streams**, **23 genres**, and **43 countries** to answer three separate questions: who is really driving stream volume once you separate lead-artist contribution from feature contribution, how concentrated is that volume by market and language, and what does the genre and collaboration mix actually look like underneath the top-line numbers.

## Business Questions
1. **Artist Contribution** — When an artist's total streams are broken into lead-artist streams versus feature streams, does the leaderboard change? Is the artist with the highest total streams necessarily the artist with the most pulling power as a headline act?
2. **Market and Language Concentration** — With streams recorded across 43 countries, is listening actually global, or is it concentrated in a small number of markets and languages?
3. **Genre and Collaboration Patterns** — Which genres actually carry the volume, and how common is collaboration across solo versus group artists?

## Dataset
- **Source:** `Spotify Streaming Performance Dataset`
- **Size:** 500 artists, 8.39M total streams
- **Coverage:** 23 genres, 43 countries of origin
- **Key fields used:** `Artist Name`, `Total Streams`, `Lead Streams`, `Feature Streams`, `Primary Genre`, `Country of Origin`, `Debut Year`, `Artist Type` (Solo/Group), `Sex`, `Primary Language`, `Collaborative Streams`, `Solo Streams`

## Tools Used
- Power BI Desktop (Power Query, Data Model, DAX)

## Data Cleaning and Preparation
This dataset arrived in noticeably better shape than the others in this portfolio, but "clean at first glance" still isn't the same as "trusted without checking." Every column was reviewed in Power Query before being loaded into the model, the same standard applied to every project here, and the checks confirmed the data was genuinely clean rather than assuming it based on the source.

The main correction was setting the correct data type on every column: numeric fields (streams, counts) as whole numbers, `Debut Year` as a proper date/numeric field rather than text, and categorical fields (`Primary Genre`, `Country of Origin`, `Artist Type`, `Sex`, `Primary Language`) confirmed as consistent text categories with no stray duplicate spellings. No duplicate artist rows, no missing values, and no invalid category values were found once those types were corrected, so no rows were removed or imputed.

## Dashboard Pages
- **Page 1 — Streaming Performance Overview:** KPI cards (`Total Artists`, `Total Streams`, `Total Genre`, `Total Country`), `Total Streams by Artist Name`, `Lead Streams by Artist`, `Feature Streams by Artist`, and `Total Streams by Country of Origin`.
- **Page 2 — Genre, Format & Audience Breakdown:** `Total Streams by Genre`, `Total Streams by Debut Year`, `Average Split: Collaborative vs Solo Streams per Artist`, `Streams by Artist Type`, `Average Streams by Sex`, and `Streams by Primary Language`.

## Key Insights
- **The total-streams leaderboard hides how each artist earned their number.** Drake tops total streams at **137.5K**, but **95K** comes from lead-artist streams and **~43K** from features. Bad Bunny's total (**125.9K**) splits almost the same way (**82K** lead, **44K** feature). Taylor Swift, by contrast, sits at **127.9K** total with **126K** earned as lead artist alone, and The Weeknd (**96K** total, **77K** lead) and Ariana Grande show the same lead-heavy pattern. Ranking by total streams alone treats a feature-heavy career and a lead-heavy career as the same thing, and they aren't.
- **Listening is heavily concentrated in the United States.** The United States accounts for **4.79M** of the **8.39M** total streams (**~57%** share) across 43 countries, with the United Kingdom a distant second at **~0.85M** (**~10%** share) and the remaining 41 countries splitting the rest.
- **Two languages carry the vast majority of streaming volume.** English (**6.1M**) and Spanish (**1.7M**) combine for **7.8M** streams (**~92%** of total volume) out of the dataset's recorded languages.
- **Two genres out of twenty-three account for nearly half of all volume.** Hip-Hop (**2.1M**) and Pop (**2.0M**) together generate **4.1M** streams (**~49%** of total volume), while the remaining 21 genres make up the rest.
- **Solo artists lead on average volume, while collaboration is close to a 50/50 split per artist.** Solo artists average **18K** streams (**57.55%**) versus **13K** (**42.45%**) for Group artists, while the average collaborative-versus-solo stream split per artist sits at **25.31K (50.61%)** collaborative to **24.69K (49.39%)** solo. *[Flagged as worth a second look rather than a confirmed causal claim, since the dataset does not break collaborative share down by artist type directly.]*
- **Streaming volume skews toward established debut eras.** Streams by debut year rise steadily and peak in the **2000s–2010s** range before tapering in recent years, indicating volume is carried largely by established catalogs rather than newly debuting artists.

## Sample DAX Measures
```dax
Total Streams = SUM('Spotify Streaming Performance Dataset'[Total Streams])

Total Artists = DISTINCTCOUNT('Spotify Streaming Performance Dataset'[Artist Name])

Total Genres = DISTINCTCOUNT('Spotify Streaming Performance Dataset'[Primary Genre])

Total Countries = DISTINCTCOUNT('Spotify Streaming Performance Dataset'[Country of Origin])

% of Total Streams =
DIVIDE(
    [Total Streams],
    CALCULATE([Total Streams], ALL('Spotify Streaming Performance Dataset')),
    0
)

Lead Stream Share % =
DIVIDE(
    SUM('Spotify Streaming Performance Dataset'[Lead Streams]),
    [Total Streams],
    0
)

Feature Stream Share % =
DIVIDE(
    SUM('Spotify Streaming Performance Dataset'[Feature Streams]),
    [Total Streams],
    0
)
