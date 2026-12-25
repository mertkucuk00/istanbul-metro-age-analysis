# Methodology: card-type test of the visitor hypothesis

## Question
The 2025 dashboard shows that some districts, above all Beyoğlu, have a much higher share of 60+ rail trips than their resident population suggests. Is this caused by older local residents, or by visitors?

- **H0:** the high 60+ share comes from older local residents.
- **H1:** the high 60+ share is linked to visitors.

## Idea of the test
In Istanbul, residents aged 65+ travel free, and Turkish citizens aged 60+ can use a discounted social card. Visitors usually pay the full fare. If 60+ trips come from older residents, they should appear on free or social cards. If there are more 60+ trips than free and social trips together, the rest must have used another card, mostly full fare or student.

`gap = share of trips recorded as 60+  −  share of trips on free or social cards`

Free cards also include people under 60 (for example disabled passengers), so a positive gap is a cautious, minimum estimate.

## Data
| Dataset (Istanbul Open Data Portal) | Used for |
|---|---|
| Rail passengers and trips by age group and station, 2024 | 60+ share |
| Hourly Public Transport Data Set, February and August 2024 | card type, hour, transfers |

Card-type data ends in December 2024, so this test uses 2024 and not 2025.

**Days used (weekdays):** 1, 2, 5, 6, 7, 8, 9 February and 1, 27, 28 August 2024.

## Data cleaning
1. Kept rail records only.
2. The August file contains only 6 complete days (1, 25, 27, 28, 30, 31). The other days hold almost no rail data and were removed.
3. The February download stopped before the end of the file. Only the complete days, 1–9 February, were used.
4. 30 August (public holiday) was removed. Weekends were checked separately.
5. Station names were standardised (Turkish letters, spelling differences) and matched by line and station.
6. For the statistical tests, stations with fewer than 5,000 trips in the February period were removed.

**Check:** both datasets count the same trips. In February the totals differ by 0.005%, and 99.7% of stations match within 0.5%. In August the card file has 5% fewer trips, so August results are less certain.

## Station groups
- **Visitor stations (23):** historic centre, Taksim area, and the two airports. Chosen by location.
- **Hospital stations (4):** a control group where real older residents are expected.
- **Other stations (300).**

## Results (weekdays)
| Group | Month | 60+ share | Free + social card share | Gap |
|---|---|---|---|---|
| Visitor | February | 25.1% | 15.0% | **+10.1** |
| Hospital | February | 13.2% | 22.0% | −8.8 |
| Other | February | 11.0% | 15.1% | −4.1 |
| Visitor | August | 32.7% | 13.3% | **+19.4** |
| Hospital | August | 12.2% | 21.6% | −9.4 |
| Other | August | 12.1% | 14.6% | −2.5 |

Here the 60+ share includes trips with unknown age in the total, so it is lower than in the 2025 dashboard.

![Card type and age by station](kart_analizi_grafik.png)

1. **Card type supports H1.** The median gap is 15 points higher at visitor stations (95% bootstrap interval: 13 to 21; permutation test p < 0.001).
2. **Airports show the same pattern.** At the Istanbul Airport terminal 29% of trips are recorded as 60+, but only 6% use a free or social card.
3. **Season supports H1.** From February to August the gap grew by 9 points at visitor stations and by about 1 point at other stations (average per station, same stations).
4. **Hours support H1.** 07:00–08:59 holds 6% of trips at visitor stations and 17% at other stations, so visitor stations have no clear morning commute peak.
5. **Transfers give weak evidence.** Transfers are 11% of trips at visitor stations and 15% at others, but the gap and the transfer share are barely related across stations (Spearman 0.13). Marmaray and M11 were excluded because their files show no transfers.
6. **Weekends give the same result** (February gap: +12.2 at visitor stations, −2.7 at others).

## Conclusion
The data does not fit H0 at visitor stations. Older local residents alone cannot explain the high 60+ share there. It is linked to places used by visitors and to full-fare cards.

This does **not** prove that the passengers are older tourists. There are two possible explanations:
- older visitors who pay the full fare, or
- visitor cards with a wrong or default birth date, which the system counts as 60+.

This data cannot separate the two. I have asked the municipality how age is assigned to cards.

## Limitations
- The data is grouped by station. It does not show the age and card type of the same person.
- No field shows nationality or tourist status.
- About 25% of February trips have unknown age.
- The portal does not define the card groups. I read `INDIRIMLI1` as mainly student and `INDIRIMLI2` as social cards.
- Only 7 weekdays in February and 3 in August were used, all in 2024.
- Visitor stations were grouped by my own judgement, after a first look at one day of data (28 August 2024).
- Some stations outside the visitor group, such as Aksaray and Vezneciler, also have a high gap.

## Tools
Excel, Power BI, and Python. The Python analysis was done with the help of an AI assistant (Claude).
