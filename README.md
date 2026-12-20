# Dubai property prices by area, 2026

What flats and villas in Dubai actually sold for, area by area: every sale
registered with the Dubai Land Department, 1 January – 18 December 2026, as medians
per square metre with the spread around them. Registered sale prices, not
asking prices.

The same table, readable and with the areas linked to their communities:
**[https://gulfplan.org/data/dubai-property-prices-by-area/](https://gulfplan.org/data/dubai-property-prices-by-area/)**

| | sales registered | areas | areas in the dataset (≥ 30 sales) | sales in them |
|---|---:|---:|---:|---:|
| flats | 115,195 | 122 | 103 | 114,986 |
| villas | 10,827 | 61 | 33 | 10,525 |

## File

`prices-by-area.csv`, one row per area and segment, most sales first within each segment.

| column | meaning |
|---|---|
| `segment` | `flat` or `villa` |
| `area` | the area exactly as the Land Department writes it |
| `known_as` | communities and projects whose sales are registered mostly under this area, when their name is not the area's |
| `sales` | registered sales in the period |
| `median_aed_per_m2` | median price per square metre, AED |
| `p25_aed_per_m2`, `p75_aed_per_m2` | lower and upper quartile per square metre, AED |
| `offplan_median_aed_per_m2`, `ready_median_aed_per_m2` | the median of off-plan and of ready sales; empty where that part alone has fewer than 30 sales |
| `median_price_aed` | median price of the whole property, AED |

## Method

The Land Department publishes every registered transaction of the year on
its open-data page: date, procedure, off-plan or ready, area, property type,
the transaction value and the property size. We take the sales group only,
keep flats and villas, and leave out the procedures that register a
development or a plot rather than a sale to a buyer. Rows that repeat field
for field are counted once.

The price per square metre of each sale is the transaction value divided by
the property size the register gives. The median is the middle sale; the
lower and upper quartiles bound the middle half of the sales, so a wide gap
between them means the area mixes very different buildings. For a villa the
register does not say whether the size is the plot or the built area, so
compare villas with villas only.

These are not asking prices, not valuations and not an index. They cover
one calendar year only, because the open data serves no earlier year, and
they move as sales are registered: the period is in the title and in
`CITATION.cff`.

An area enters the dataset with at least 30 registered sales in the
segment; the threshold is the same for every row.

## How to cite

> Chechetov, A. (2026). *Dubai property prices by area:
> registered sales, 1 January – 18 December 2026*. Gulf Plan. https://gulfplan.org/data/dubai-property-prices-by-area/. https://doi.org/10.5281/zenodo.25459878

## Source and licence

Source: [Dubai Land Department, open data: transactions](https://dubailand.gov.ae/en/open-data/real-estate-data/), read
18 December 2026. The medians, quartiles and counts are our computation from
that data and are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use them freely,
with a credit and a link to https://gulfplan.org/data/dubai-property-prices-by-area/.

Each refresh of the page is a new commit here, tagged with its date.
