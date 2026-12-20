# UK Railway Analytics

An end-to-end analysis of 31,653 UK railway ticket transactions. The raw CSV was cleaned in Python, modeled as a star schema in SQL, and turned into a five-page Power BI dashboard covering sales, tickets, stations and journey delays.

This was our graduation project for the **Digital Egypt Pioneers Initiative (DEPI) – Professional Data Analysis Track, 2026**.

![UK Railway Analytics landing page](images/00_landing_page.jpg)

## The problem

A railway operator sells tickets online and at stations, and some journeys run late or get cancelled. We wanted answers to a few practical questions:

1. How does revenue move from month to month?
2. Which ticket classes, ticket types and sales channels bring in the money?
3. Which stations and routes are the busiest, and where do disruptions pile up?
4. What are the main reported causes of delays?
5. How do refund requests relate to journey status?
6. Can the data be trusted as it is, or do the blanks need explaining first?

## The data

One flat file, `railway.csv`: 31,653 rows and 18 columns, with journeys from January to April 2024.

| Group | Columns |
|---|---|
| Purchase | Transaction ID, Date of Purchase, Time of Purchase, Purchase Type, Payment Method, Price |
| Ticket | Railcard, Ticket Class, Ticket Type |
| Journey | Departure Station, Arrival Destination, Date of Journey, Departure Time, Arrival Time, Actual Arrival Time |
| Outcome | Journey Status, Reason for Delay, Refund Request |

## How we built it

### 1. Cleaning in Python
Notebook: [`notebooks/railway_cleaning.ipynb`](notebooks/railway_cleaning.ipynb)

- Parsed the purchase and journey dates (`%m/%d/%Y`) and the four time columns (`%H:%M:%S`).
- Checked for duplicate transaction IDs and duplicate rows, zero or negative prices, and stations where departure equals arrival.
- Checked that purchase dates don't fall after the journey date, and looked at journeys where the arrival time is earlier than departure (overnight trips, so a day was added when calculating duration).
- Looked for leading and trailing spaces in every text column.
- Found one inconsistent label, `Signal failure`, and standardized it to `Signal Failure`.
- Cross-checked the blanks against journey status before deciding what to do with them (more on that below).
- Exported the result as `railway_cleaned.csv`.

### 2. Modeling in SQL
The flat file was split into one fact table and seven dimensions.

![Star schema](images/data_model.jpg)

| Table | What it holds |
|---|---|
| `FactRailwayTransactions` | Transaction ID, price, refund flag, purchase and journey date keys, station / ticket / payment / purchase type / status / delay reason keys, and the purchase, departure, arrival and actual arrival times |
| `DimDate` | Full date, year, quarter, month, month name, day, day name (used for both purchase date and journey date) |
| `DimStation` | Station names (used for both departure and arrival) |
| `DimTicket` | Ticket class, ticket type, railcard |
| `DimPayment` | Payment method |
| `DimPurchaseType` | Online / Station |
| `DimJourneyStatus` | On Time / Delayed / Cancelled |
| `DimDelayReason` | Reported delay reasons |

### 3. Dashboard in Power BI
File: [`powerbi/UK_Railway_Dashboard.pbix`](powerbi/UK_Railway_Dashboard.pbix)

A landing page plus five report pages, with navigation buttons on every page and slicers for date, purchase type, ticket class and journey status.

| Page | Focus |
|---|---|
| Overview | Headline KPIs, monthly revenue, refunds, top delay reasons, data quality |
| Sales & Revenue | Revenue by month, purchase type, payment method and ticket type |
| Tickets & Railcard | Ticket mix, average price trend, railcard usage |
| Stations & Passengers | Busiest stations and routes, demand by class |
| Journey & Delay | On-time rate, disruptions by hour, station and month |

## What we found

**Headline numbers:** 31.7K transactions, 741.92K total revenue, 23.44 average ticket price, 86.82% on-time rate, 3.53% refund request rate.

![Overview page](images/01_overview.jpg)

### Sales and tickets
- **Revenue bounces around instead of trending.** Monthly revenue was about 205K in January, dropped to 154K in February (-24.9%), recovered to 195K in March and settled at 187K in April.
- **Standard class carries the revenue.** Standard brings in 591.9K against 149.3K for First Class, which is about 80% of the two combined. Standard is also 90.3% of all tickets. A First Class ticket averages 48.86, roughly double the overall average.
- **Advance tickets lead.** Advance is 41.7% of revenue, Off-Peak 30.1% and Anytime 28.2%.
- **Online and station revenue are almost even** (51.6% vs 48.4%), but online is 58.5% of all tickets. Working that back from the dashboard figures, a ticket bought at the station averages roughly 27 and an online one roughly 21, so station customers spend more per ticket.
- **Credit cards dominate payments:** 469.5K (63%), then contactless at 219.4K (30%) and debit cards at 53.0K (7%).
- **Two thirds of tickets use no railcard** (66.1%). Adult railcards are 15.3%, Disabled 9.8% and Senior 8.9%.

![Sales page](images/02_sales_revenue.jpg)

![Tickets and railcard page](images/03_tickets_railcard.jpg)

### Stations and routes
- 32 stations in total. **Manchester Piccadilly** is the top departure station (5,650 trips) and **Birmingham New Street** is the top arrival station (7,742).
- The busiest route is **Manchester Piccadilly → Liverpool Lime Street** with 4,628 trips, followed by London Euston → Birmingham New Street (4,209) and London Kings Cross → York (3,922).

![Stations page](images/04_stations_passengers.jpg)

### Reliability and delays
- **13.18% of journeys are disrupted:** about 1.9K cancelled and 2.3K delayed.
- **Weather is the most reported cause** with 927 cases, followed by technical issues (472), signal failures (451), staffing (355) and traffic (87).
- **Disruptions spike around 8 AM** departures.
- **Raw counts hide the real problem stations.** Liverpool Lime Street and Manchester Piccadilly have the most disruptions, but they are also big stations. Dividing disruptions by departures (both numbers are on the dashboard) gives a clearer picture:

| Departure station | Disruptions | Departures | Disruption rate |
|---|---|---|---|
| Liverpool Lime Street | 1,134 | 4,561 | ~24.9% |
| Manchester Piccadilly | 987 | 5,650 | ~17.5% |
| Birmingham New Street | 268 | 2,136 | ~12.5% |
| York | 115 | 927 | ~12.4% |
| London Euston | 515 | 4,954 | ~10.4% |
| London Paddington | 423 | 4,500 | ~9.4% |
| London Kings Cross | 339 | 4,229 | ~8.0% |
| London St Pancras | 290 | 3,891 | ~7.5% |

Liverpool Lime Street is disrupted about twice as often as the network as a whole (13.18%), while the London terminals sit below it.

![Journey and delay page](images/05_journey_delay.jpg)

### Data quality: blanks aren't always errors
The overview page lists three columns with missing values. Checking them against journey status showed that most of them have a reason:

| Column | Blanks | What they actually are |
|---|---|---|
| Reason for Delay | 27,481 | Matches the number of on-time journeys. Nothing was delayed, so there is no reason to record. |
| Actual Arrival Time | 1,880 | Matches the cancelled journeys. They never arrived. |
| Railcard | 20,918 | Matches the "No Railcard" group (66.1% of tickets). These are customers without a railcard. |

So filling or dropping these would have distorted the analysis. We left them as they are and treated each one as "not applicable" rather than "missing".

## Recommendations we drew from this

1. **Go after the stations with the highest disruption rate** (Liverpool Lime Street first), not just the ones with the highest counts.
2. **Prepare weather contingency plans**, and look at technical issues and signal failures as the next two causes.
3. **Look at the 8 AM departure window** to see what is causing the morning spike.
4. **Watch monthly revenue** and the Standard / First Class split, since February's drop was large.
5. **Compare online and station sales** by average ticket value, ticket mix and refunds before changing the sales strategy.
6. **Keep "not applicable" separate from "missing"** in reporting so KPIs stay reliable.

Some follow-up questions we didn't get to: whether revenue moves with reliability, how refund rates differ between on-time, delayed and cancelled journeys, and how railcard holders spend compared to everyone else.

## Repository structure

```
uk-railway-analytics/
├── README.md
├── data/            # railway.csv and the cleaned file (see note below)
├── notebooks/       # Python cleaning notebook
├── sql/             # star schema scripts
├── powerbi/         # Power BI dashboard (.pbix)
├── presentation/    # final project slides
└── images/          # dashboard screenshots and the data model
```

## How to open it

- **Dashboard:** open `powerbi/UK_Railway_Dashboard.pbix` in Power BI Desktop (Windows).
- **Cleaning notebook:** needs Python with `pandas`. The notebook reads the raw file from a local path, so change `file_path` at the top to wherever you saved `railway.csv`.
- **Slides:** `presentation/UK_Railway_DEPI_Graduation_Project.pptx`

## Tools

Python (pandas), SQL, Power BI (DAX, data modeling)

## Team

DEPI Professional Data Analysis Track, Round 5

- Eslam Saleh Mohamed Rashad
- Mahmoud Amin Mahmoud Amin
- Ahmed Mohamed Mohamed Elmimi
- Nour Wael Mahmoud Bakr
- Mariam Ibrahem Elsaied Ghalwash
