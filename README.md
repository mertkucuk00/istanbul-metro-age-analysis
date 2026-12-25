# Who uses Istanbul's metro? Age groups by district (2025)

I wanted to know why the share of passengers aged 60+ changes between districts in Istanbul.

![Dashboard](metro_panel_resim.png)

## What I found
- Beyoğlu has the highest 60+ share: **36%** of rail trips. The average is 18%.
- But only **15%** of the people who live in Beyoğlu are 60+. So residents do not explain the difference.
- The share is about 50% at tourist stations such as Taksim and Sultanahmet.
- Visitors are a likely reason, but this is not fully proven. See the card test below.

## Card test (2024)
Older residents in Istanbul usually travel with free or discounted cards. So I compared the 60+ share with the share of these cards at each station.

![Card test](kart_analizi_grafik.png)

- At visitor stations, 25% of trips are 60+, but only 15% use free or discounted cards.
- At other stations, 11% of trips are 60+, and 15% use these cards.
- So older residents alone cannot explain the high share at visitor stations.
- These passengers may be older visitors, or visitor cards with a wrong birth date. This data cannot separate the two.

Weekdays, 1–9 February 2024. Details: [METHODOLOGY.md](METHODOLOGY.md)

## Data
- Rail trips by age group, 2025: [Istanbul Open Data Portal](https://data.ibb.gov.tr/dataset/yas-grubuna-gore-rayli-sistemler-istasyon-bazli-yolcu-ve-yolculuk-sayilari/resource/7aec630d-2757-4da0-97f1-71b140abd818) (678,010 rows, 1.13 billion trips)
- Population by age and district, 2025: TurkStat (TÜİK)

## Tools
Excel (pivot tables), Power BI (data model, DAX, dashboard) and Python (card test)

## Limits
- 15% of trips have no age information. I did not include them in the shares.
- The district is where the trip started, not where the passenger lives.
- Some tourist cards may be recorded as 60+. I asked the municipality about this and I am waiting for an answer.

## What I learned
The hardest part was to understand the differences between districts. I learned to compare two data sources and to question the data before making a conclusion.

I used an AI assistant (Claude) for guidance, data checks, preparing the population file, and the Python analysis and methodology of the card test.
