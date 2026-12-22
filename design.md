# HarvestIQ – Design Document


## 1. Data Flow

### Input Files
- 12 monthly transaction files from December 2025 to November 2026.
- Agmarknet daily market prices and arrivals for Shivamogga and Sagar APMCs.

### Cleaning Steps
- Standardise dates, transaction types, varieties, grades and rates.
- Convert bags into quintals using the agreed 65 kg per bag conversion.
- Separate advance payments and adjust them appropriately.
- Identify duplicate, test and invalid records.
- Validate missing values, quantities and prices.
- Anonymise farmer/member identities.

### Output Tables
- Member Supply
- Tender Sales
- Member
- Buyer
- Arecanut Type
- Calendar
- Daily Market Price

## 2. Database Design

The project will use DuckDB and Parquet for data storage and processing.

| Table | Purpose |
|---|---|
| Member Supply | Member-wise procurement details |
| Tender Sales | Tender sales and selling prices |
| Member | Coded member information |
| Buyer | Buyer details |
| Arecanut Type | Variety and grade information |
| Calendar | Date and time-related information |
| Daily Market Price | Public APMC market prices and arrivals |

Python and SQL will be used for data transformation and processing.

## 3. Business Measures

The dashboard will include the following measures as defined in the client brief:

- Purchase rate per quintal.
- Purchase price compared with Shivamogga APMC modal price.
- Weekly tender price compared with APMC price.
- Tender margin compared with the previous four weeks' average purchase rate.
- Number of days taken to pay members.
- Annual member supply.
- Members whose supply decreased by 50% or more.

## 4. Data Validation Checks

The following checks will be performed:

- Validate transaction dates.
- Validate arecanut type and variety.
- Check quantity and unit consistency.
- Validate purchase and selling rates.
- Identify duplicate and test records.
- Check advance payment adjustments.
- Identify missing or invalid values.
- Reconcile source records with loaded, corrected and excluded records.
- Record reasons for excluded records.

## 5. Public Market Data

Public market data will be collected from Agmarknet or data.gov.in.

The required fields include:

- Market name.
- Commodity and variety.
- Date.
- Modal price.
- Market arrivals.
- Data source.
- Download date.

Missing market dates will be recorded. Public market data will not be manually modified.

## 6. Privacy and Security

- Farmer names and phone numbers will not be displayed in dashboards.
- Coded member identities will be used.
- Raw transaction files will not be uploaded to GitHub.
- Personal information will not be included in logs, reports or screenshots.

## 7. Dashboard Modules

The Streamlit dashboard will contain:

1. Business Overview
2. Procurement Analysis
3. Market Price Comparison
4. Tender Analytics
5. Member Supply Analysis
6. Data Quality Report

## 8. Open Questions for Client Approval

The following points require client confirmation:

- Should Saraku and Gorabalu be compared with public market prices?
- How should advances and members with no supply be handled?
- Should Chali be treated as a separate arecanut type?

No assumptions will be finalised until the client confirms these points.

## 9. Development Plan

- Load and inspect the 12 monthly transaction files.
- Reconcile source and processed record counts.
- Complete the first data slice using one month of transaction data and corresponding public market data.
- Submit this design document to the client for review and approval.
- Pause development beyond the first data slice until written client approval or written permission is received.

## 10. Client Approval

**Client Contact:** Shwetha Hegde  
**Organisation:** Tunga Valley Areca Growers' Cooperative Society Ltd.  
**Document Version:** 1.0  
**Date Sent to Client:** To be updated with actual send date  
**Approval Status:** Pending Client Review  
**Approval Date:** To be updated after written approval