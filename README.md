# Social Media Intelligence

**Pratik Kumar · Excel marketing analytics portfolio**

[Download the Excel workbook](./Social-Media-Intelligence.xlsx?raw=1). On Dashboard, edit the contribution per approved conversion to see how campaign ROI changes. Green cells are inputs.

## What the numbers say

Across 1,143 Facebook ads, campaign 916 had the lowest cost per approval (6.24 spend units, 24 approvals). Campaign 1178 delivered the most approvals (872) at 63.83 each. Before shifting budget, test whether campaign 916 can sustain its lower acquisition cost at higher spend.

![Approved conversions by campaign: 916 had 24, 936 had 183, and 1178 had 872.](docs/images/approvals.svg)

![Cost per approval by campaign: 916 cost 6.24, 936 cost 15.81, and 1178 cost 63.83 spend units.](docs/images/cost-per-approval.svg)

## Data and calculations

Campaigns contains three totals grouped by xyz_campaign_id from the public [Sales Conversion Optimization dataset](https://www.kaggle.com/datasets/loveall/clicks-conversion-tracking), using [this CSV mirror](https://github.com/SusanCloy/KAG_ConversionAnalysis/blob/main/KAG_conversion_data.csv). Spend is summed before display rounding. Click-through rate divides total clicks by impressions. Cost per approval divides spend by approved conversions.

Scenario ROI equals (approved conversions × assumed unit contribution − spend) / spend. The default of 25 spend-currency units is illustrative. The source omits revenue, margins and follower counts. Enter comparable observed net follower changes in Campaigns G2:G4 to calculate the descriptive spend–growth correlation. With only three campaigns, it cannot establish a causal effect.
