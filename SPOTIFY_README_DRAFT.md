# Spotify Streaming Performance: A Global Artist and Genre Analysis

A Power BI dashboard analyzing global streaming performance across 500 artists, 8 million
total streams, 23 genres, and 43 countries, built to answer one question the total-streams
leaderboard doesn't answer on its own: who is actually driving that volume, and where is it
really coming from.

## Table of Contents
- [Overview]
- [Business Questions]
- [Dataset]
- [Tools Used]
- [Data Cleaning and Preparation]
- [Dashboard Pages]
- [Key Insights]
- [Sample DAX Measures]
- [Data Quality Notes and Limitations]
- [Repository Structure]
- [Links]
- [Author]

## Overview
This project analyzes a global Spotify streaming dataset covering 500 artists, 23 genres, and
43 countries, to answer three separate questions: who is really driving stream volume once
you separate lead-artist contribution from feature contribution, how concentrated is that
volume by market and language, and what does the genre and collaboration mix actually look
like underneath the top-line numbers.

## Business Questions
1. **Artist Contribution** — When an artist's total streams are broken into lead-artist
streams versus feature streams, does the leaderboard change? Is the artist with the highest
total streams necessarily the artist with the most pulling power as a headline act?
2. **Market and Language Concentration** — With streams recorded across 43 countries, is
listening actually global, or is it concentrated in a small number of markets and languages?
3. **Genre and Collaboration Patterns** — Which genres actually carry the volume, and how
common is collaboration across solo versus group artists?

## Dataset
- **Source:** Spotify Streaming Performance Dataset
- **Size:** 500 artists, 8 million total streams
- **Coverage:** 23 genres, 43 countries of origin
- **Key fields used:** Artist Name, Total Streams, Lead Streams, Feature Streams, Genre,
Country of Origin, Debut Year, Artist Type (Solo/Group), Sex, Primary Language,
Collaborative Streams, Solo Streams

## Tools Used
- Power BI Desktop (Power Query, Data Model, DAX)

## Data Cleaning and Preparation
This dataset arrived in noticeably better shape than the others in this portfolio, but "clean at
first glance" still isn't the same as "trusted without checking." Every column was reviewed in
Power Query before being loaded into the model, the same standard applied to every project
here, and the checks confirmed the data was genuinely clean rather than assuming it based on
the source.

The main correction was setting the correct data type on every column, numeric fields (streams,
counts) as whole numbers, Debut Year as a proper date/numeric field rather than text, and
categorical fields (Genre, Country of Origin, Artist Type, Sex, Primary Language) confirmed as
consistent text categories with no stray duplicate spellings. No duplicate artist rows, no missing
values, and no invalid category values were found once those types were corrected, so no rows
were removed or imputed. This is one of the few projects in this portfolio where the raw data
held up under inspection.

## Dashboard Pages
### Streaming Performance Overview
KPI cards: Total Artists, Total Streams, Total Genre, Total Country
Visuals: Total Streams by Artist Name, Lead Streams by Artist, Feature Streams by Artist,
Total Streams by Country of Origin, Total Streams by Genre, Total Streams by Debut Year,
Average Split: Collaborative vs Solo Streams per Artist, Streams by Artist Type, Streams by
Sex, Streams by Primary Language

## Key Insights
- **The total-streams leaderboard hides how each artist earned their number.** Drake tops
total streams at 137.5K, but only 95K of that is lead-artist streams, the remaining ~43K comes
from features. Bad Bunny's total (125.9K) splits almost the same way: 82K lead, 44K feature.
Taylor Swift, by contrast, sits at 127.9K total with 126K of it earned as lead artist alone, and
The Weeknd and Ariana Grande show the same pattern, nearly all of their total streams come
from lead work, not features. Ranking by total streams alone treats a feature-heavy career and
a lead-heavy career as the same thing, and they aren't.
- **Listening is heavily concentrated in one country.** The United States accounts for 4.79M
of the full 8M streams, roughly 60 percent, from a dataset spanning 43 countries. The United
Kingdom is a distant second at approximately 852K (about 11 percent). The remaining 41
countries split the rest.
- **Two languages carry nearly all streaming volume.** English accounts for 6.1M of 8M
streams (about 76 percent) and Spanish accounts for 1.7M (about 21 percent). Together, that's
roughly 97 percent of all streams from just two of the dataset's languages.
- **Two genres out of twenty-three carry about half the volume.** Hip-Hop (2.1M) and Pop
(2.0M) together account for roughly 4.1M streams, just over half of the dataset's total 8M,
while the remaining 21 genres split the other half.
- **Solo artists dominate by volume, but collaboration is close to a 50/50 habit on average.**
Solo artists account for 57.55 percent of total streams by artist type versus 42.45 percent for
groups, yet the average collaborative-versus-solo stream split per artist sits almost evenly at
50.61 percent collaborative to 49.39 percent solo. That suggests collaboration isn't a
group-artist habit specifically, it shows up across the board. *[Flagging this as worth a second
look rather than a confirmed causal claim, since the dataset doesn't break collaborative share
down by artist type directly.]*
- **Streaming volume still skews toward artists who debuted years ago, not artists debuting
now.** Streams by debut year show a clear build-up and peak in the 2000s-to-2010s range,
tapering toward the most recent years, indicating the top of this dataset is carried more by
established catalogs than by newly debuting artists.

## Sample DAX Measures
*[I don't have your actual DAX syntax for this dashboard — send me the measures you wrote
(or the ones you want me to help you write) and I'll document them here in the same style as
the DataCo and Discount Motors measures, e.g. Lead Stream Share %, Feature Stream Share
%, Total Streams, Total Artists, etc.]*

## Data Quality Notes and Limitations
- Lead-stream and feature-stream figures are only shown for the top 6–10 artists on their
respective charts, so the lead-versus-feature comparison above is confirmed directly for
Drake, Bad Bunny, Taylor Swift, The Weeknd, and Ariana Grande, and is an informed estimate
for artists outside those top lists.
- The collaborative-versus-solo split is reported as an artist-level average, not a total-stream
share, so it should not be read as "half of all streams are collaborative." It means the typical
artist in this dataset splits their own streams roughly evenly between collaborative and solo
work.
- Market concentration (United States at ~60 percent) has not yet been cross-checked against
whether that reflects genuine listening concentration or a sampling/reporting bias in how the
dataset was compiled. Worth stating plainly rather than treating as settled.


## Repository Structure
```
├── data/
│   └── Spotify_Streaming_Performance_Dataset.csv
├── powerbi/
│   └── Spotify_Streaming_Performance.pbix
├── docs/
│   └── screenshots/
├── README.md
```

## Links
- Medium article: [https://medium.com/@ulasistanley1/analyzing-spotify-dataset-containing-500-artists-and-8-million-streams-taught-me-about-trusting-a-e3554b14829a?sharedUserId=ulasistanley1]
- 
- LinkedIn post: [https://lnkd.in/p/eQYuGhsq]

## Author
**Ulasi Chukwuma Obinna**
Data Analyst
Email: ulasistanley1@gmail.com
GitHub: https://github.com/Krystalkrys001
Medium: https://medium.com/@ulasistanley1
LinkedIn: https://www.linkedin.com/in/chukwuma-obinna-ulasi-082198413/
