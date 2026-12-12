# Digital Payments Adoption: Egypt vs Gulf

> **Where exactly does digital payment growth break: access, trust, or activation? And what does each country and segment need?**

An end-to-end analytics project on a 1,000,000-respondent survey of financial inclusion and digital payment behavior (2014-2024), comparing **Egypt** with six **Gulf (GCC)** markets. Built with **SQL Server, Power Query, DAX and Power BI**.

![Dashboard](dashboard.png)

---

## Key findings

| Question | Finding |
|---|---|
| How big is the gap? | Egypt adoption is **68%** vs **~97%** in the Gulf: a gap of **28.3 pp** (overall adoption: 86%). |
| Where does it break first? | **Access.** Account ownership is **55% vs 93%** (38 pp), the widest gap on the access-to-usage ladder. Internet access: 71% vs 96%. |
| Is activation a problem? | Partly. Among respondents who are *enabled* (smartphone + internet + account), **86.7%** of Egyptians adopt vs **96-99%** in each Gulf country. |
| Is trust a barrier? | In Egypt, yes. Average fraud concern is similar across markets (about 3.1 / 5), but Egypt's adoption falls **31.3 pp** when fraud concern goes from low (1-2) to high (4-5). The Gulf barely reacts. |
| Does income matter? | Egypt's adoption falls from **100% to 61%** between the highest and lowest income bands. The Gulf falls from 99% to 80%. |
| Is the gap closing? | Yes, slowly. The Egypt-Gulf gap narrowed from roughly 39 pp (2014) to roughly 22 pp (2024). Each year is a different sample, so this is a trend in samples, not in the same people. |
| What does each country need? | Egypt: **Access** is the main barrier. All six Gulf markets are classified **Mature**: the opportunity is depth (multi-channel use), not reach. |

> These are associations in survey data, not causal effects.

---

## Dataset

- **Source file:** `digital_payments_adoption_1M.csv` (1,000,000 rows, 21 columns, 2014-2024).
- **Grain:** one row = one survey respondent.
- **Markets:** Egypt (379,787 respondents) and Gulf (620,213): Saudi Arabia, UAE, Oman, Kuwait, Qatar, Bahrain.
- **Important:** each `survey_year` is an independent sample, and responses are **unweighted**.

| Group | Columns |
|---|---|
| Identifiers | `respondent_id`, `country`, `survey_year` |
| Demographics | `gender`, `age`, `age_group`, `education`, `residence`, `employment_status`, `monthly_income_usd` |
| Access | `smartphone_ownership`, `internet_access`, `account_ownership` |
| Behavior | `digital_payment_adoption`, `mobile_payment`, `online_purchase`, `bill_payment_online`, `merchant_payment`, `payment_frequency` |
| Attitudes | `trust_score_1_5`, `fraud_concern_1_5` |

---

## Pipeline

```
CSV  ->  SQL Server (raw staging)  ->  quality checks  ->    Power Query  ->  cleaning  ->  DAX  ->  Power BI
```

1. **Load** (`01_load.sql`): all columns loaded as `NVARCHAR(100)` into `stg_survey` so the load never fails on a bad value. The staging table is raw and is never updated or deleted.
2. **Quality checks** (`02_quality_checks.sql`, read-only), covering:
   - duplicate `respondent_id`
   - NULL / empty values per column
   - spelling variants in categorical columns
   - impossible numeric ranges (age, income, trust, fraud)
   - values that fail type casting
   - income outliers per country (beyond 3 x IQR above Q3)
   - logical contradictions: adopters with no channel used, non-adopters with a channel, online purchase without internet, mobile payment without a smartphone, `payment_frequency = None` for adopters
   - `age_group` inconsistent with `age`
3. **Cleaning** (`03_clean.sql`): types enforced, decisions documented in the table below.
5. **Reporting:** DAX measures and a single-page Power BI dashboard.


## Key definitions and measures

**Enabled** = owns a smartphone **and** has internet access **and** owns an account.
**Activation Rate** = enabled respondents who adopt digital payments / all enabled respondents.

```DAX
Adoption Rate = AVERAGE ( Survey[digital_payment_adoption] )

Gap (pp) = ( [Egypt Adoption] - [Gulf Adoption] ) * 100

Activation Rate = DIVIDE ( [Enabled Adopters], [Enabled Respondents] )

Fraud Drop (pp) =
VAR LowF  = CALCULATE ( [Adoption Rate], Survey[fraud_concern_1_5] <= 2 )
VAR HighF = CALCULATE ( [Adoption Rate], Survey[fraud_concern_1_5] >= 4 )
RETURN ( LowF - HighF ) * 100

Main Barrier =
VAR Acc   = [Account Ownership Rate]
VAR Act   = [Activation Rate]
VAR Trust = [Avg Trust]
RETURN
SWITCH (
    TRUE (),
    Acc < 0.70, "Access",
    Act < 0.90, "Activation",
    Trust < 3.8, "Trust",
    "Mature - cross-sell"
)
```

`Main Barrier` is a **rule-based** classification. The thresholds (70% account ownership, 90% activation, 3.8 average trust) are analytical choices, not industry standards, and the rules are evaluated in order. Egypt's activation (86.7%) is also below 90%, but Access takes precedence.

---

## Dashboard walkthrough

| Visual | Question it answers |
|---|---|
| KPI cards | How big is the gap, and what are Egypt's access, activation and fraud-sensitivity numbers? |
| Trend by survey year | Is the gap closing? |
| Access-to-usage ladder | Where along the journey does Egypt fall behind? |
| Adoption by income band | Which income groups are most affected? |
| Adoption by fraud concern | Is trust a barrier, and for whom? |
| Country priority table | What is the main barrier in each country? |
| Key insights | What should we do about it? |

---

## Recommendations (hypotheses to test)

1. **Egypt, access first:** expand account access (mobile wallets, low-friction onboarding, agent / merchant acceptance points), prioritizing lower-income and lower-education segments, where the gap is widest.
2. **Egypt, trust second:** address fraud concern for people who already have the means to pay digitally (visible dispute resolution, payment-protection messaging, secure checkout).
3. **Gulf markets:** adoption is near saturation (93-99%). The opportunity is **depth**: moving single-channel users to multi-channel use (74% multi-channel today).

---

## Limitations

- **Samples, not a panel:** each survey year is a different group of people. Trends compare samples.
- **Unweighted:** Egypt is about 38% of respondents. Overall rates (for example the 86% overall adoption) are influenced by that sample mix and are not a market-size estimate.
- **Adoption above account ownership in Egypt (68% vs 55%):** adopters do not all own a formal account. This may reflect mobile wallets, shared or agent-based access, or how the survey defines the variables. It was kept as is and is flagged here.
- **`Enabled` is a strict definition** (all three conditions), so many adopters fall outside it. Activation is therefore a measure of conversion among the fully enabled, not of all adopters.
- **`Main Barrier` thresholds** are judgment calls.
- Survey data shows associations, not causes.

---


## Tools

SQL Server (T-SQL) | Power Query | DAX | Power BI Desktop

---

## Author

**Ali** | Data Analyst

_Part of a series of fintech and payments analytics projects._
