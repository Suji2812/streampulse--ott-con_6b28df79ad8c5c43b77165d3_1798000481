# StreamPulse
 
OTT content licensing and royalty management, built on Salesforce (Developer Edition).
 
StreamPulse records which studio owns which title, where and when it may be streamed, how many views it gets, and what royalty the studio is owed each month.
 
## Features
 
- Data model for studios, titles, territories, licences, view logs and royalties
- Licence approval process
- Daily flow that targets licences ending in 30 days
- Tiered royalty calculation in Apex, with rates held in Custom Metadata
- Monthly batch job and scheduler
- Lightning Web Component dashboard
- Four royalty and performance reports
 
## How it works
 
1. A licence is submitted and approved, which makes it active.
2. Views are recorded in view logs.
3. The monthly batch combines view logs, active licences and royalty tiers.
4. It creates royalty statements and lines.
5. The dashboard and reports display the results.
 
## Data model
 
| Parent | Children (one-to-many) |
|---|---|
| `Studio__c` | Content titles, royalty statements |
| `Content_Title__c` | Licence agreements, view logs, royalty lines |
| `Territory__c` | Licence territories, view logs, royalty lines |
| `Licence_Agreement__c` | Licence territories, royalty lines |
| `Royalty_Statement__c` | Royalty lines |
 
| Object | Purpose | Key fields (`__c`) |
|---|---|---|
| `Studio__c` | Content owner | Studio_Code, Country, Email, Phone, Status |
| `Content_Title__c` | Movie or series | Studio, Content_type, Language, Duration, Release_Date, Status |
| `Territory__c` | Streaming region | Country_Code, Region, Currency, Status |
| `Licence_Agreement__c` | Distribution contract | Content_Title, Start_Date, End_Date, Agreement_Status, Approval_Status, Contract_Value, Payment_Terms, Renewal_Required |
| `Licence_Territory__c` | Junction: licence and territory | Licence_Agreement, Territory, Start_Date, End_Date, Status |
| `View_Log__c` | View counts | Content_Title, Territory, View_Date, View_Count, Platform |
| `Royalty_Statement__c` | Monthly studio summary | Studio, Statement_Month, Total_Views, Total_Royalty, Status, Generated_Date, Processing_Key |
| `Royalty_Line__c` | Calculation detail | Royalty_Statement, Content_Title, Territory, Licence_Agreement, Total_Views, Applied_Rate, Royalty_Amount, Processing_Key |
| `Royalty_Tier__mdt` | Rate slabs | Territory_Code, Minimum_Views, Maximum_Views, Rate_Per_View, Active |
 
`Licence_Territory__c` has two master-detail parents. `Royalty_Line__c` is master-detail to its statement. `Processing_Key__c` is a unique external ID on statements and lines.
 
## Licence management
 
**Approval process** (`Licence Agreement Approval`)
- Entry criteria: Agreement Status is `Draft` and Approval Status is not `Approved`
- On submit: Approval Status becomes `Pending` and the record locks
- On approval: Approval Status `Approved`, Agreement Status `Active`
- On rejection: Approval Status `Rejected` and the record unlocks
 
**Expiry reminder** (`Licence_Expiry_Reminder_Daily`): a schedule-triggered flow that runs daily, checks for agreements ending in 30 days and calls an email action.
 
## Royalty calculation
 
| Class | Role |
|---|---|
| `LicenceValidationService` | Checks that a licence covers a territory on the view date |
| `RoyaltyTierService` | Returns active tiers for a territory, lowest first |
| `RoyaltyCalculationService` | Applies the tiers and returns a per-slab breakdown |
 
Rates are progressive. For India (three tiers), the test results imply:
 
| Views | Rate per view |
|---|---|
| First 100,000 | 0.10 |
| 100,001 to 1,000,000 | 0.08 |
| Above 1,000,000 | 0.05 |
 
Example: 200,000 views = (100,000 × 0.10) + (100,000 × 0.08) = 18,000.
 
## Batch processing
 
- `MonthlyRoyaltyBatch` takes any date, works on that calendar month and iterates over titles that have a studio
- `MonthlyRoyaltyScheduler` runs it for the previous month, in batches of 10
- The scheduled job `Monthly Royalty` shows its next run on the 1st of the month at 1:00 AM
 
## Dashboard and reports
 
The `StreamPulse Dashboard` page shows royalty statements, royalty line details, overall totals and a monthly overview, served by `RoyaltyDashboardController`.
 
Reports: Studio-wise Royalty, Monthly Royalty, Territory-wise Views, Content Performance.
 
## Testing
 
| Class | Coverage |
|---|---|
| `LicenceValidationService` | 96% |
| `RoyaltyCalculationService` | 96% |
| `RoyaltyTierService` | 100% |
 
Anonymous Apex checks passed for slab boundaries (0, 100,000, 100,001, 200,000, 1,000,000, 1,500,000 views) and for dates inside and outside a licence. `MonthlyRoyaltyBatchTest` exists; its coverage is not documented.
 
## Documentation
 
| Module | Folder |
|---|---|
| Data modelling | [Data Modelling and Integration](Data%20Modelling%20and%20Integration) |
| Licence management | [Licence Management](Licence%20Management) |
| Royalty calculation | [Royalty Calculation](Royalty%20Calculation) |
| View logs and batch | [View Logs and Batch Processing](View%20Logs%20and%20Batch%20Processing) |
| LWC and reports | [LWC & Reports](LWC%20%26%20Reports) |
 
## Team
 
| Member | Module |
|---|---|
| Sujitha Bodicherla (team lead) | Data model and integration, testing |
| Iliyaz | Licence management |
| Tharun | Royalty calculation |
| Sukanya | View logs and batch processing |
| Mahesh | LWC and reports |
 
