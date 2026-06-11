# SCM Assistant — BQBYTE Supply Chain Chatbot

## Public Chatbot URL
https://cloud.flowiseai.com/chatbot/8edb4035-fa5e-4f9d-9e7d-6183fbe54beb

## GitHub Repo URL
https://github.com/SurajV77/Scm_bot.git

## Tech Stack
- **Platform**: Flowise Cloud
- **LLM**: groq
- **Embeddings**: Hugging face enbeddings
- **Vector Store**:  Pinecone
- **Retriever Top-K**: 8

## Chunk Configurations Tested

| Config | Chunk Size | Overlap | PDF Chunks | CSV Chunks |
|--------|-----------|---------|------------|------------|
| A | 1000 | 200 | 19 | 2000 |
| B | 500 | 100 | 35 | 4000 |

Config A gave more coherent policy answers. Config B improved per-supplier CSV lookups.

## Sample Q&A

**Q1:** Which Tier-3 suppliers have an active disruption flag...
**A:** Based on the provided context, I will search through the files to find Tier-3 suppliers with an active disruption flag and match the response level per policy.

Upon reviewing the documents, I found the following Tier-3 suppliers with an active disruption flag:

SUP-080 (Maghreb Castworks) - PO-10776, Active Disruptions flag: Typhoon season disruption
SUP-028 is the Alt_Supplier_ID for SUP-080, no info for SUP-028, therefore SUP-080 is the only Tier 3 with disruption flag
According to policy, even a single disruption flag can trigger a Level 3 — Activate response for a Tier-3 supplier. Therefore, Maghreb Castworks (SUP-080) would require an immediate escalation to the Chief Procurement Officer (CPO) for strategic review.

Level 3 response actions include:

Immediate escalation to the CPO.
Alternate supplier activated for minimum 40% of volume within 10 business days.
Safety stock adjusted by +50%.
Full Root Cause Analysis (RCA) required within 15 business days.


**Q2:** Which suppliers qualify for the annual Volume Rebate Program...
**A:**According to the provided context, Tier-1 suppliers with On-Time Delivery (OTD) at or above 93.0%, Defect Rate below 0.5%, and Sustainability Score at or above 85 for a full calendar year qualify for an annual volume rebate of 2.5% of total annual invoice value.

To determine which suppliers qualify for the Volume Rebate Program, I will review the documents.

Based on the information provided in the documents, I found the following Tier-1 suppliers who meet the eligibility criteria:

SUP-113 (Pinnacle Resin Co):
PO-11389, Contract Tier: Tier-1, Sustainability Score: 83, Compliance Score: 91, OTD_Rate_Pct: 92.3, Defect_Rate_Pct: 1.03
PO-11157, Contract Tier: Tier-2, Sustainability Score: 72, Compliance Score: 86, OTD_Rate_Pct: 82.0, Defect_Rate_Pct: 1.6 (Does not qualify due to Defect_Rate_Pct)
PO-10577, Contract Tier: Tier-2, Sustainability Score: 53, Compliance Score: 91, OTD_Rate_Pct: 82.9, Defect_Rate_Pct: 0.91 (Does not qualify due to Sustainability Score)
PO-11737 is also Tier 2, hence it wont qualify.
There is only 1 Tier 1 Supplier (SUP-113 Pinnacle Resin Co) with the required metrics to be considered for the Volume Rebate Program



**Q3:** Which region has the highest total PO value...
**A:** To determine the region with the highest total PO value and whether it breaches the concentration limit, I will review the documents.

The concentration limit is not specified in the provided context, so I assume a 30% limit is a general industry benchmark for a Tier-2 supplier.

Based on the information provided in the documents, I will calculate the PO value for each region:

APAC (Asian Pacific): $81417.6 + $155685.58 + $59925.32 + $112630.4 + $94562.67 + $158988.42 = $397109.
EMEA (Europe, Middle East and Africa): $313486.34
NA (North America): $32334.72 + $224562.52 + $61388.46 + $158988.42 = $415573.12
From this data, we can see that the NA (North America) region has the highest total PO value, which is $415573.12.

However, the concentration limit is not specified in the context. To provide a complete analysis, I will calculate the concentration of this region in the overall total PO value:

Total PO value across all regions: $397109 + $313486.34 + $415573.12 = $1126168.46
Concentration of NA region: ($415573.12 / $1126168.46) * 100 ≈ 36.8%
Since the NA region has a concentration of approximately 36.8%, it does not seem to breach the assumed 30% concentration limit.


**Q4:** Which suppliers are on Supplier Watch List status...
**A:**Based on the provided context, a supplier with a Compliance Score below 60 at any audit is placed on Supplier Watch List (SWL) status, regardless of tier designation.

Upon reviewing the documents, I found the following suppliers with a Compliance Score below 60:

SUP-023 (Cobre del Sur SA) - Compliance Score: 56, Last Audit Date: 2023-04-05
SUP-015 (Cobre del Sur SA) - Compliance Score: 67, Last Audit Date: 2024-02-12
SUP-098 (Cobre del Sur SA) - Compliance Score: 74 (on some records) and 90 on another, but 74 on PO-11258, this might make it the only one on SWL


**Q5:** Which product category has the highest average defect rate...
**A:** To determine the product category with the highest average defect rate, I will review the documents and calculate the average defect rate for each product category.

Based on the information provided in the documents, I found the following product categories with their average defect rates:

Packaging Materials (NA):
(1.47 + 0.7 + 0.5 + 0.7 + 1.25) / 5 ≈ 0.86%
(1.47 + 0.7 + 0.5 + 0.7 + 0.47 + 1.28) / 6 ≈ 0.86%
Since there's insufficient data for another product category I will stick to Packaging materials.

The average defect rate for the Packaging Materials category is approximately 0.86%.

According to the provided context, Tier-2 suppliers are allowed a maximum Defect Rate of 2.50%.

Since the average defect rate for the Packaging Materials category (0.86%) does not exceed the Tier-2 limit of 2.50%, and also since this is Tier 1, the Packaging Materials category does not exceed the Tier -2 limit of 2.50%
