# Capstone 3: EmporiUm East Region Sales Analysis (Power BI)

## Project Overview

EmporiUm is a "virtual student bookstore" that sells through both physical stores and online. I built a Power BI report for the **East region** (New York and Connecticut) so the regional director, territory managers and store managers can see how sales performed from 2022 to 2025, what drives revenue, and which books sell best.

**Scope:** East region only, January 2022 through December 2025, in-store and online sales combined.
**Regional team:** Director Ana Jilani, New York manager See Ellefson, Connecticut manager Ellen Lemon. The region has 20 stores (12 in New York, 8 in Connecticut).

**Video walkthrough:** [Watch the 10-minute video](Elmorry_capstone3_video.mp4)
**Presentation slides:** [View the slides](Elmorry_capstone3_presentation.pptx)

## Tools Used

- **Power BI Desktop:** Power Query for cleaning and shaping, a star-style data model, DAX for a calculated column and a measure, and four visuals across two report pages
- **Power BI Service:** published copy of the report
- **Git and GitHub:** version control, with commits across the week

## Report Pages

**Page 1: East Region Sales Trend and Categories, 2022-2025**
- Line chart: monthly sales across the full period
- Column chart: sales by product category

**Page 2: Top-Selling Books and Sales by State: East Region**
- Donut chart: each state's share of sales
- Table: top 10 best-selling general-audience books with authors (textbooks excluded)

## Key Findings

### 1. Sales are growing fast, and 2025 was the biggest year

| Year | Total Sales | In-Store | Online |
|---|---|---|---|
| 2022 | $1,549,792 | $1,086,635 | $463,158 |
| 2023 | $2,457,869 | $1,597,181 | $860,688 |
| 2024 | $2,450,382 | $1,602,618 | $847,764 |
| 2025 | $4,219,055 | $2,436,605 | $1,782,449 |

East region sales total **$10,677,098**. After a flat 2023 to 2024, sales jumped **72% in 2025**. Online grew fastest (up 110% over 2024, against 52% for stores). The best month was August 2025 ($602,861) and the weakest was July 2022 ($89,508).

### 2. New York is about 70% of the region

| State | Sales | Share | Stores | Online Share of State Sales |
|---|---|---|---|---|
| New York | $7,474,605 | 70.0% | 12 | 42% |
| Connecticut | $3,202,493 | 30.0% | 8 | 25% |

### 3. Technology & Accessories carries the region

| Category | Sales | Share |
|---|---|---|
| Technology & Accessories | $7,845,545 | 73.5% |
| Textbooks | $1,674,780 | 15.7% |
| Apparel and Merchandise | $429,069 | 4.0% |
| Art Supplies | $373,501 | 3.5% |
| Books (General) | $200,520 | 1.9% |
| Stationery and Supplies | $153,683 | 1.4% |

Technology is nearly three quarters of revenue. Stationery and Supplies has almost as many transactions as Technology (11,392 vs 11,526) but only 1.4% of the revenue, because the items are low-priced. General books are small today but grew more than fourfold in 2025 ($28,634 to $125,031).

### 4. Top 10 best-selling general-audience books (by units sold)

| Rank | Book | Author | Units Sold |
|---|---|---|---|
| 1 | 1984 | George Orwell | 135 |
| 2 | The Art of War | Sun Tzu | 133 |
| 3 | Of Mice and Men | John Steinbeck | 131 |
| 4 | The Power of Habit | Charles Duhigg | 131 |
| 5 | To Kill a Mockingbird | Harper Lee | 128 |
| 6 | Mockingjay | Suzanne Collins | 127 |
| 7 | Meditations | Marcus Aurelius | 126 |
| 8 | Harry Potter and the Sorcerer's Stone | J.K. Rowling | 124 |
| 9 | The Lord of the Rings | J.R.R. Tolkien | 118 |
| 10 | In Defense of Food | Michael Pollan | 117 |

"Top-selling" is measured in units sold, because it shows what students actually buy and not just which books are priced highest.

## Business Recommendation

**Focus the East region's growth effort on Technology & Accessories first.**

I compared four possible levers using the sales data. The 10% lift and the "match New York" scenarios are assumptions for comparison, not forecasts.

| Option | Estimated Added Sales | Why |
|---|---|---|
| **10% lift in Technology & Accessories** | **$784,554** | Largest category, 73.5% of revenue |
| Bring Connecticut stores up to New York's average sales per store | about $495,000 | New York stores average about $360,900 each in-store sales vs about $299,000 in Connecticut |
| 10% lift in Textbooks | $167,478 | Second-largest category, but less than a quarter of the Technology upside |
| 10% lift in General Books | $20,052 | Fast-growing but still only 1.9% of revenue |

A 10% lift in Technology alone is worth more than closing the whole Connecticut store gap, and nearly five times the Textbook option. Because online sales grew 110% in 2025, I'd target Technology promotions online as well as in stores. Connecticut's online share (25%) is far below New York's (42%), so that is the next place to look.

**Limits of this analysis:** The data has no marketing cost, margin or customer information, so I can't say whether any lift is profitable, only how big the revenue opportunity is.

## How I Cleaned and Modeled the Data

I combined the in-store and online sales tables into one `Sales` table with a `Channel` column, and joined it to a `Products` table on product number so every sale gets its category from one source.

| Problem found | What I did |
|---|---|
| 53,282 in-store rows had `#N/A` in the Category column | Removed that column and rebuilt categories by joining to Products on product number |
| Category names were inconsistent ("General" vs "Books (General)", trailing spaces) | Used the Products table as the single source of category names |
| Store locations used "NY" and "CT" but online sales used full state names | Standardized to "New York" and "Connecticut" |
| Store list included stores outside my region | Filtered by state to the 20 East stores instead of hard-coding store IDs |
| 2,400 exact duplicate rows in online sales (about 1.9% in every state) | Removed duplicates, which took out about $55,305 of double-counted East sales |
| The product "1984" was read as a number | Set the Product column to text before matching |
| Two book titles use censored asterisks that are spelled differently in Products and in the book list | Compared titles with asterisks removed, so all 90 books matched an author |

**Modeling decisions:** both channels included; textbooks and non-book products excluded from the book list because they have no author; a calculated `Month Start` column groups each sale into its month so the line chart reads cleanly.

**Checks I ran:** I recalculated the totals separately in Python. The report matches: $10,677,098.20 total, 54,004 rows, New York $7,474,605 and Connecticut $3,202,493.

## Visualizations

<img width="1146" height="644" alt="page1" src="https://github.com/user-attachments/assets/51fdf41e-2a67-4898-bc89-c45429bc5206" />

<img width="1125" height="632" alt="page2" src="https://github.com/user-attachments/assets/a372e05f-64ba-4e08-82f0-b9fe72c885b7" />


## Recorded Video Presentation

[Watch my recorded capstone presentation](Elmorry_capstone3_video.mp4)

The video walks through all four required charts, a filter interaction, how I cleaned and modeled the data, and my recommendation.

## Project Files

- [Elmorry_capstone3.pbix](Elmorry_capstone3.pbix): the Power BI report
- [Capstone3_Sample_Sales.xlsx](Capstone3_Sample_Sales.xlsx): source sales data
- [book_list.txt](book_list.txt): book titles and authors
- [Elmorry_capstone3_presentation.pptx](Elmorry_capstone3_presentation.pptx): slides for the in-class presentation
- [Elmorry_capstone3_video.mp4](Elmorry_capstone3_video.mp4): recorded walkthrough
- [README.md](README.md): project overview, findings and recommendation

## How to Open

Open `Elmorry_capstone3.pbix` in Power BI Desktop. If Power BI asks for the data location, point the `book_list` query at the `book_list.txt` file in this folder and the sales queries at `Capstone3_Sample_Sales.xlsx`.<img width="1146" height="644" alt="page1" src="https://github.com/user-attachments/assets/ea5af2bf-d43d-473a-85fd-4c830ae27963" />
