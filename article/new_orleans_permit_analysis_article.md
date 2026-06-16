# New Orleans permit timelines, outcomes, and open-application risk

This analysis was prepared to help New Orleans residents, applicants, builders, and public observers understand what the city's public permit data says about application-to-issuance timelines, unsuccessful terminal outcomes, open application age, fees, and project-description signals.

Analysis by **Tommaso De Santis**, data analyst. Similar analyses for other jurisdictions in Louisiana and other states, as well as machine learning models to predict delays and review times, are available upon request by contacting **info@optimizmsolutions.com**. To stay updated about future analyses, follow [Optimizm Solutions on LinkedIn](https://www.linkedin.com/company/optimizm-solutions).

## Source data

* [Permits - BLDS](https://data.nola.gov/Housing-Land-Use-and-Blight/Permits-BLDS/72f9-bi28): 456,680 rows covering applications from 2012-01-01 through 2026-06-11.
* [Permit Application Data for the Office of Business and External Services](https://data.nola.gov/Housing-Land-Use-and-Blight/Permit-Application-Data-for-the-Office-of-Business-/aib5-en5t): 186,686 rows covering applications from 2015-03-20 through 2024-12-03.
* [Building Permits 2018-present](https://data.nola.gov/Housing-Land-Use-and-Blight/Building-Permits-2018-present/nbcf-m6c2): 35,720 rows.
* [Permits](https://data.nola.gov/Housing-Land-Use-and-Blight/Permits/rcm3-fn58): 343,004 rows covering applications from 2002-02-03 through 2026-06-12.
* Raw CSV downloads totaled 491.9 MB. Data was downloaded on 2026-06-15.

The main timeline analysis uses the BLDS table because it has the strongest combination of application date, issue date, permit type, status, fee, valuation, and contractor fields. Outcome-rate analysis uses the Office of Business and External Services application table because it has current status, reason, and issue-date fields suited to pre-issuance outcomes.

## Definitions used

The City One Stop application page provides plain-English descriptions for some application types. For the remaining labels, the City source tables publish the category as a permit type or class field. The BLDS data dictionary defines `PermitTypeDesc` as the specific permit type full name.

| Label | City source meaning used here |
|:--|:--|
| Accessory Sign | City One Stop describes this as a sign permit for a sign attached to or painted on a structure. |
| Accessory Structure | City One Stop describes this as construction or modification of a detached accessory structure such as a shed, garage, gazebo, or similar building. |
| Attached Sign | City source-table category label from the loaded permit-type fields. |
| Banner | City source-table category label from the loaded permit-type fields. |
| Billboard | City One Stop lists Billboard as an application type. |
| Construction Loop | City source-table category label from the loaded permit-type fields. |
| Demolition | City One Stop describes demolition/building-debris removal as destroying or removing a building or building debris. |
| Driveway/ Curb Cut and Restoration | City One Stop describes this as creating or modifying property access to the public right-of-way. |
| Dumpster/Construction Zone | City One Stop describes this as right-of-way occupation by construction equipment, dumpsters, or storage containers. |
| Electric Vehicle Charger: Electrical | City source-table category label from the loaded permit-type fields. |
| Electric Vehicle Charger: Installation | City One Stop describes this as installing an electric-vehicle charging station. |
| Electrical Repair / Replacement / Addition | City source-table category label from the loaded permit-type fields. |
| Electrical Service / Circuit / Feeder | City source-table category label from the loaded permit-type fields. |
| Electrical Vacancy | City source-table category label from the loaded permit-type fields. |
| EV Charger - Electrical | City source-table category label from the loaded permit-type fields. |
| EV Charger - Installation | City One Stop describes this as installing an electric-vehicle charging station. |
| General Mechanical | City source-table category label from the loaded permit-type fields. |
| HDLC COA | City source-table category label from the loaded permit-type fields. |
| Hoists | City source-table category label from the loaded permit-type fields. |
| Interior Demolition | City One Stop describes this as interior remodeling demolition work. |
| Mechanical Fuel Gas | City source-table category label from the loaded permit-type fields. |
| Mechanical HVAC | City source-table category label from the loaded permit-type fields. |
| Mow to Own Program | City source-table category label from the loaded permit-type fields. |
| Mural | City source-table category label from the loaded permit-type fields. |
| New Construction | City One Stop describes this as construction of a new residential or commercial building. |
| Renovation (Non-Structural) | City One Stop describes this as remodeling that does not require structural or load-bearing changes. |
| Renovation (Structural) | City One Stop describes this as remodeling that requires structural or load-bearing changes. |
| RTA Shelter | City One Stop describes this as a regional transportation permit for shelters. |
| Small Cell Installation | City source-table category label from the loaded permit-type fields. |
| Solar | City source-table category label from the loaded permit-type fields. |
| Solar Commercial or Modification (Any Land-Use) | City source-table category label from the loaded permit-type fields. |
| Special Event - Master | City One Stop describes this as a special-event permit for events on public property such as parks, streets, or squares. |
| Street Cut | City One Stop describes this as right-of-way excavation involving street cuts or boring. |
| Streetlight Banner | City One Stop describes this as a banner permit for public streets, sidewalks, or other public property. |
| Swimming Pool | City One Stop describes this as installation or repair of residential or commercial in-ground or above-ground pools. |
| Vacancy | City source-table category label from the loaded permit-type fields. |
| Variance | City source-table category label from the loaded permit-type fields. |
| VCC General Work | City source-table category label from the loaded permit-type fields. |

Outcome buckets in the unsuccessful-outcomes chart are normalized from City status, reason, disposition, issue-date, and exit-reason fields. The BLDS dictionary defines `StatusCurrent` as the most recently completed event in the permit workflow, `StatusCurrentMapped` as the BLDS-standardized status value, and the older Permits table defines `ExitReason` as the closing reason for closed permit applications.

Architect/engineer names: the public source tables do not have a clean dedicated architect or engineer name field. Some records mention architects or engineers in contractor and applicant text fields, especially BLDS `ContractorCompanyName` paired with `ContractorTrade` and `ContractorTradeMapped`, and the older Permits table's `Applicant` and `Contractors` fields.

## Timelines by permit type

![Issuance time by permit type](charts/timeline_by_permit_type.png)

Among permit types with at least 30 issued records, the largest issued categories were Electrical Service / Circuit / Feeder, Renovation (Non-Structural), Mechanical Fuel Gas, Mechanical HVAC, and Electrical Repair / Replacement / Addition. Several of these common trade categories had a median issuance time of zero or one day, meaning at least half of issued records in those categories were issued the same day or next day.

The longest median timelines were concentrated in lower-volume or infrastructure-heavy categories. RTA Shelter had a median of 968 days across 345 issued records. Variance had a median of 166 days. Small Cell Installation had a median of 82 days and a p90 of 404 days. New Construction had 10,111 issued records, a median of 37 days, and a p90 of 232 days.

For nonexperts, the p90 value is a useful planning number: 90% of issued permits in that category were issued at or below that number, while 10% took longer.

## Issuance distribution for major types

![Distribution of issuance time for common permit types](charts/issuance_distribution_major_types.png)

Each row in this chart is one common permit type. The line inside the box is the median. The box shows the middle half of issued records. The whiskers show the remaining typical range after excluding plotted outliers. The x-axis is days from application to issuance. Values above two years are clipped at the right edge so one extreme record does not dominate the scale.

## Trend by application year

![Timeline trend by application year](charts/timeline_trend_by_year.png)

The annual median was zero days from 2012 through 2019, then rose to three days in 2020, seven days in 2021, and ten days in 2022. The 75th percentile shows more movement than the median: it was zero days in 2012, ten days in 2019, twenty days in 2020, and thirty-three days in 2022 and 2024.

This chart is based on issued records with valid application-to-issuance timelines. Negative durations and durations above ten years were excluded as invalid.

## Unsuccessful terminal outcomes

![Unsuccessful terminal outcomes](charts/unsuccessful_rate_by_type.png)

Outcome rates use mature applications at least 180 days old with terminal outcomes. The broader unsuccessful measure includes rejected or failed, denied, withdrawn, canceled or voided, abandoned, and expired before issuance. Expiration after issuance is excluded from the pre-issuance failure measure.

The highest unsuccessful terminal rates among analyzed groups were Banner at 49.0%, Special Event - Master at 32.2%, Accessory Sign at 25.2%, EV Charger - Electrical at 21.1%, and Demolition at 20.9%. The stacked bars show that expiration before issuance was the largest visible component for many of the highest-rate categories. Direct denial was much smaller than the broader unsuccessful-outcome rate in most of the top categories.

## Open applications and current-status age

![Open application age by permit type](charts/open_age_by_type.png)

The BLDS table had 37,734 records treated as currently open or unresolved for backlog orientation. Open application age is the number of days between application date and the data download date.

![Status bottlenecks](charts/status_bottlenecks.png)

Among statuses with at least 30 open or unresolved records, Inspection Phase had a median current-status age of 2,923 days across 55 records. Application Accepted had a median of 727 days across 6,535 records. In Review had a median of 702 days across 8,230 records.

These status figures describe where open records sat at download time. They do not reconstruct every review step or the full sequence of review events.

## Fees and project descriptions

![Median fees by permit type](charts/median_fees_by_type.png)

Fee analysis excludes zero and missing fees from the distribution because those records can reflect waived fees, incomplete fee capture, or processes using a different fee field. Among permit types with usable positive fee data, New Construction had the highest median fee at $1,370. Small Cell Installation had a median of $1,000. Renovation (Structural) had a median of $460 across 18,288 records, while Dumpster/Construction Zone had a median of $255 across 7,893 records.

![Project keywords associated with longer waits](charts/keyword_timeline.png)

Description keywords are simple text matches in applicant or staff descriptions. Descriptions containing change of use had a median issuance time of 36 days across 1,137 issued records with usable timelines. Certificate of occupancy descriptions had a median of 17 days. Accessory structure, sign, foundation, new construction, roof, demolition, and windows keyword groups were lower on the median but still had p90 values near or above three months in several cases.

## Methodology

Columns were normalized to snake_case. Likely date columns were parsed using metadata date types and column-name patterns. Application-to-issuance time is issue date minus application date. Open age is the download date minus application date. Current-status age uses a status date when available, otherwise application date. Grouped timeline and rate tables use n >= 30. Mature outcome rates use applications at least 180 days old with terminal outcomes. Outcomes are based on status, reason, disposition, and issue-date fields when available.

The main timeline analysis used 389,901 issued records with valid application-to-issuance timelines and excluded 4,601 invalid issuance durations.

## Limits of the records

The public tables do not provide full review-cycle history, reviewer comments, or complete reasons for every rejection or delay. Status fields are current or summarized fields, so status bottlenecks describe where open applications sit now, rather than every step they passed through. The data cannot reliably identify the exact reviewer reason for most delays, whether an applicant resubmitted corrected documents, how many review rounds occurred, or whether a wait was caused by the applicant, the agency, another department, or an external approval.

Exact address-level results are excluded from this article.
