# Airbnb Market Intelligence: Global Listings, Host Performance and Review Analysis

## Executive Summary

This project explores Airbnb listing, host, pricing, and review data across 10 international cities to understand the characteristics of the accommodation market and identify patterns that can support data-informed business decisions.

The analysis covers **279,712 listings, 182,024 unique hosts, and more than 5.37 million review records**. Using Python, Pandas, Jupyter Notebook, and Power BI, the project involved dataset inspection, data cleaning, exploratory data analysis, validation, data modelling, and interactive dashboard development.

The final deliverable is a four-page Power BI dashboard covering:

- Airbnb Market Overview
- Pricing and Property Analysis
- Host Performance Analysis
- Review Activity and Listing Scores

The findings reveal that the market is largely dominated by entire-place accommodation, particularly apartments, while most hosts manage only one listing. Review activity also varies considerably across cities and over time.

Beyond identifying patterns, the project demonstrates the importance of data quality, appropriate analytical methods, accurate interpretation, and communicating findings in a way that supports business understanding and decision-making.

## Key Insights

### 1. Airbnb Listings Are Concentrated in a Few Cities

Paris has the largest number of listings, with **64,690 listings**, representing approximately **23.13%** of the entire dataset. New York, Sydney, Rome, and Rio de Janeiro follow.

### 2. Entire Apartments Dominate Property Types

Entire apartments account for **138,989 listings (49.69%)**, making them the most common property type. Entire-place accommodation also represents **65.07%** of listings by room type.

### 3. Most Hosts Manage a Single Listing

Approximately **82.5% of hosts manage one listing**, while only **0.8% manage more than 10 listings**. This indicates that the dataset is predominantly made up of individual or small-scale hosts.

### 4. Review Activity Increased Over Time

Annual review records increased substantially, reaching approximately **1.63 million in 2019**. The 2020 and 2021 figures are lower, but the 2021 dataset is incomplete and should not be interpreted as a full-year comparison.

### 5. Listing Ratings Are Generally High

The average available listing review score is approximately **93.4 out of 100**, with a median of 96. Ratings vary across cities, with Mexico City recording an average of approximately 94.84 and Hong Kong approximately 89.71.

### 6. Data Limitations Matter When Interpreting Results

The pricing data does not contain a currency field. Therefore, raw prices across different cities cannot be directly compared as though they were in the same currency. In addition, some host-performance fields were empty, limiting the analysis that could reliably be performed using those variables.

## Demonstrated Skills

- **Business Problem Understanding:** Translating broad questions about Airbnb's market, listings, hosts, and customer review activity into measurable analytical questions.
- **Data Analysis:** Inspecting, cleaning, transforming, and analysing large datasets using Python and Pandas.
- **Data Visualization:** Developing meaningful visualizations and interactive dashboards using Power BI.
- **Data Modelling:** Integrating listings and reviews using a one-to-many relationship based on listing IDs.
- **Data Quality Assurance:** Checking missing values, duplicates, invalid values, data types, and relationships.
- **Analytical Thinking:** Identifying trends, distributions, differences, and patterns across cities and host categories.
- **Business Interpretation:** Translating analytical findings into practical observations and recommendations.
- **Documentation:** Recording the analytical process, assumptions, validation checks, limitations, and findings.
- **Professional Communication:** Presenting results through structured dashboards and clear written explanations.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data preparation, inspection, and analysis |
| Pandas | Data cleaning, manipulation, aggregation, and validation |
| NumPy | Numerical operations and analytical support |
| Matplotlib | Exploratory data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| Power BI | Data modelling, DAX measures, and dashboard development |
| CSV | Data storage and exchange |
| Git | Version control |
| GitHub | Project hosting and documentation |

## Data Source

The project uses two datasets:

### 1. Listings Dataset

Contains information about Airbnb properties and hosts, including:

- Listing ID
- Host ID
- City
- Room type
- Property type
- Price
- Accommodation capacity
- Host registration date
- Superhost status
- Host identity verification
- Review scores

### 2. Reviews Dataset

Contains review activity information, including:

- Review ID
- Listing ID
- Reviewer ID
- Review date

The two datasets were integrated through the common `listing_id` field.

### Dataset Coverage and Size

| Dataset | Records |
|---|---:|
| Listings | 279,712 |
| Reviews | 5,373,143 |
| Unique Hosts | 182,024 |
| Cities | 10 |

The review dataset contains dates ranging from November 2008 to March 2021.

## Business Question

The project was guided by the following central business question:

> How can Airbnb listing, host, pricing, and review data across different cities be analysed to understand market distribution, property characteristics, host performance, and customer review activity, and what insights can support better business and operational decisions?

The analysis was further divided into the following questions:

1. How are Airbnb listings distributed across the selected cities?
2. Which room types and property types dominate the market?
3. How do prices and accommodation characteristics vary within individual cities?
4. What are the characteristics of hosts in terms of listing portfolios, superhost status, and identity verification?
5. How has review activity changed over time and across cities?
6. How do listing review scores differ across cities?
7. What limitations in the available data should be considered before making business decisions?

## Methodology

The project followed a structured data analytics workflow, beginning with understanding the business problem and datasets before proceeding to cleaning, analysis, validation, modelling, and dashboard development.

### 1. Business Understanding

The first stage involved defining the purpose of the analysis and identifying the business areas that could be investigated using the available datasets.

The analysis focused on market distribution, property characteristics, pricing, host profiles, and review activity.

### 2. Dataset Inspection and Quality Assessment

Both datasets were inspected to understand their structure, data types, records, columns, and suitability for analysis.

The quality assessment included:

- Checking dataset dimensions and column names.
- Identifying missing values.
- Checking duplicate records and unique identifiers.
- Inspecting numerical distributions.
- Identifying invalid or unusual values.
- Checking date fields and data types.
- Reviewing the consistency of the listing identifiers used to integrate the datasets.

### 3. Data Cleaning and Preparation

Python and Pandas were used to prepare the datasets for analysis.

The preparation process included handling data types, inspecting missing values, checking duplicate records, validating numerical fields, and preparing the cleaned datasets for Power BI.

The cleaned datasets were saved as CSV files for subsequent analysis and visualization.

### 4. Exploratory Data Analysis

Exploratory data analysis was conducted to understand the characteristics and distributions of the data.

The analysis examined:

- Listing distribution by city.
- Room type and property type distributions.
- Host listing portfolios.
- Property prices and accommodation capacity.
- Host characteristics.
- Review activity over time.
- Review activity by city.
- Listing review scores.

### 5. Data Modelling and Integration

The cleaned Listings and Reviews datasets were imported into Power BI.

A one-to-many relationship was established using `listing_id`:

- `Listings_Cleaned[listing_id]` — One side.
- `Reviews_Cleaned[listing_id]` — Many side.

The relationship was active and used single-direction filtering.

This model allowed review activity to be analysed alongside listing-level information.

### 6. Dashboard Development

Power BI was used to create four analytical dashboard pages, supported by DAX measures, calculated columns, filters, and visualizations.

The dashboard was designed to present the findings in a structured and accessible manner.

## Process

### 1. Data Loading and Inspection

Imported the Listings and Reviews datasets into Jupyter Notebook using Pandas.

Inspected the dataset dimensions, column structures, data types, and initial records to understand the available information.

### 2. Data Quality Assessment

Performed quality checks to identify missing values, duplicate identifiers, invalid values, and inconsistencies.

The Listings dataset contained **279,712 records and 279,712 unique listing IDs**, with no duplicate listing IDs.

The Reviews dataset contained **5,373,143 records and 5,372,983 unique review IDs**. Although 160 review ID values appeared more than once, there were no duplicate combinations of `listing_id` and `review_id`.

This distinction was important to avoid incorrectly removing potentially valid review records.

### 3. Data Cleaning and Transformation

Applied the necessary data preparation steps using Pandas.

The process included:

- Reviewing missing values and their potential impact.
- Checking duplicate records using appropriate identifiers.
- Inspecting numerical columns for invalid values.
- Preparing date fields for time-based analysis.
- Ensuring relevant fields were suitable for analysis and visualization.
- Exporting the cleaned datasets to CSV format.

### 4. Analytical Validation

Performed checks to ensure the prepared datasets were suitable for further analysis.

Validation included checking unique listing identifiers, duplicate review combinations, numerical values, date ranges, and the relationship between the two datasets.

The analysis retained the distinction between missing information and genuine zero values rather than automatically treating them as equivalent.

### 5. Power BI Integration

Loaded the cleaned CSV files into Power BI and established the relationship between the Listings and Reviews tables.

Created the required DAX measures and calculated columns to support the dashboard analysis.

### 6. Dashboard Design and Development

Developed four dashboard pages to organize the analysis into clear business themes.

Each page was designed to answer a particular set of analytical questions and communicate the results through relevant visualizations.

## Business Question Insights and Recommendations

### 1. Market Distribution and Property Characteristics

**Observation:**

Paris has the highest listing count, with 64,690 listings (23.13%). Entire apartments are the dominant property type, accounting for 138,989 listings (49.69%). Entire-place accommodation represents 65.07% of the room-type distribution.

**Business Interpretation:**

The findings show that the selected Airbnb markets have a strong concentration of entire-place accommodation. The distribution also suggests that market characteristics differ across cities.

**Recommendation:**

- Analyse property demand and supply at the individual city level.
- Use property-type distribution to understand the accommodation options available in each market.
- Investigate opportunities for property categories that are less represented in particular cities.
- Avoid assuming that the largest listing count automatically represents the highest demand or profitability.

### 2. Pricing and Property Analysis

**Observation:**

Property prices and accommodation characteristics were analysed to understand pricing patterns within the selected cities.

However, the dataset does not include a currency field.

**Business Interpretation:**

Price differences between cities cannot be interpreted as direct differences in affordability or market value without first identifying and standardizing the currencies.

**Recommendation:**

- Conduct price comparisons within individual cities.
- Use median prices alongside averages to reduce the influence of unusually high values.
- Consider accommodation capacity and property type when examining pricing patterns.
- Obtain verified currency information before conducting cross-city price comparisons.

### 3. Host Performance Analysis

**Observation:**

Approximately 82.5% of hosts manage one listing, while 15.1% manage between two and five listings. Only 0.8% manage more than ten listings.

The analysis also examined superhost status, host identity verification, and host registration trends.

**Business Interpretation:**

The host population is largely made up of hosts managing small listing portfolios. This provides useful context for understanding the structure of the marketplace.

**Recommendation:**

- Consider different support and engagement approaches for individual hosts and multi-listing hosts.
- Monitor the distribution of superhost status across cities.
- Examine identity verification patterns to understand host profile differences.
- Use host registration trends to understand how the host population has developed over time.

### 4. Review Activity and Listing Scores

**Observation:**

Review activity increased substantially over the years, reaching approximately 1.63 million records in 2019.

The average available listing review score was approximately 93.4 out of 100.

Review activity also varied across cities, with Paris recording 1,213,727 review records and Rome recording 1,113,360.

**Business Interpretation:**

Review activity provides an indication of recorded guest engagement with listings. Listing scores provide an additional perspective on reported guest ratings.

However, review volume alone does not establish customer satisfaction, booking demand, or property performance.

**Recommendation:**

- Monitor review activity across cities and over time.
- Investigate listings with unusually high or low review activity.
- Use review scores alongside other operational and customer experience information.
- Collect written review comments in future analysis to support qualitative and sentiment analysis.

## Stakeholder Recommended Next Steps

### High Priority

#### 1. Improve Data Completeness

**Action:** Improve the availability and reliability of important listing and host information.

**Specific Steps:**

- Investigate missing listing and host attributes.
- Obtain complete and verified host response and acceptance information where available.
- Ensure pricing records include identifiable currencies.
- Establish regular data quality checks.

#### 2. Strengthen City-Level Market Analysis

**Action:** Support better market understanding through city-specific analysis.

**Specific Steps:**

- Compare property and room-type distributions within each city.
- Investigate differences in accommodation capacity and pricing.
- Obtain local market and currency information before making cross-city comparisons.
- Combine listing information with additional market indicators where available.

#### 3. Improve Customer Review Analysis

**Action:** Use review information to gain a deeper understanding of guest experience.

**Specific Steps:**

- Obtain written review comments where permitted.
- Monitor review activity and listing scores.
- Investigate listings with unusual review patterns.
- Develop customer feedback analysis using additional qualitative data.

### Medium Priority

#### 1. Develop More Detailed Host Analysis

**Action:** Understand the differences between individual hosts and hosts managing multiple properties.

**Specific Steps:**

- Examine listing portfolios by city.
- Investigate the relationship between superhost status and available listing scores.
- Analyse host registration trends.
- Obtain more complete host performance information.

#### 2. Expand Pricing Analysis

**Action:** Improve the accuracy and usefulness of pricing comparisons.

**Specific Steps:**

- Add verified currency information.
- Standardize currencies where cross-city comparisons are required.
- Examine pricing by room type, property type, and accommodation capacity.
- Investigate price distributions and unusual values within individual cities.

### Low Priority

#### 1. Explore Advanced Analytical Techniques

**Action:** Extend the analysis beyond descriptive statistics.

**Specific Steps:**

- Explore clustering to identify listing segments with similar characteristics.
- Investigate relationships between listing attributes and available review scores.
- Explore time-series analysis of review activity.
- Consider predictive modelling when additional relevant data becomes available.

## Recommendations for Further Analysis

The current project provides a foundation for more detailed Airbnb market intelligence. The following areas could improve the depth of future analysis:

### 1. Occupancy and Booking Analysis

Integrate booking and availability datasets to examine occupancy rates, booking patterns, and seasonal demand.

### 2. Revenue and Financial Performance

Obtain verified booking and revenue information to investigate revenue patterns and property-level financial performance.

### 3. Customer Sentiment Analysis

Obtain written guest reviews and apply natural language processing techniques to identify recurring customer concerns, positive experiences, and improvement opportunities.

### 4. Advanced Host Performance Analysis

Integrate more complete host response, acceptance, and operational information to support a more comprehensive assessment of host performance.

### 5. Predictive Analytics

Explore machine learning techniques to identify listing segments, predict review activity, or investigate factors associated with listing scores, provided sufficient relevant data is available.

## Testing and Validation

Testing and validation were important throughout the project to ensure that the analysis was based on reliable data.

The following checks were performed:

| Validation Area | Result |
|---|---:|
| Listings record count | 279,712 |
| Unique listing IDs | 279,712 |
| Duplicate listing IDs | 0 |
| Reviews record count | 5,373,143 |
| Unique review IDs | 5,372,983 |
| Duplicate listing ID + review ID combinations | 0 |
| Unique hosts | 182,024 |
| Cities represented | 10 |
| Listings with non-positive accommodation capacity | 85 flagged for review |

The Listings and Reviews datasets were also integrated in Power BI using the `listing_id` relationship.

**Important Validation Considerations**

- Repeated review IDs were not automatically treated as duplicate review records because the listing ID and review ID combinations were unique.
- The 85 listings with non-positive accommodation capacity were flagged rather than automatically deleted.
- Missing values were considered in the interpretation of relevant measures.
- The review data ends in March 2021, making 2021 an incomplete year.
- The host response and acceptance fields inspected in Power BI were empty and were excluded from the host performance analysis.

## Integration and Collaboration

The project integrated multiple stages of the analytics workflow:

- Python and Pandas were used for data inspection, preparation, and analysis.
- Jupyter Notebook supported an interactive and documented analytical process.
- Cleaned CSV datasets provided a consistent handover between Python and Power BI.
- Power BI integrated the Listings and Reviews datasets through a defined relational model.
- DAX measures and calculated columns supported the required business calculations.
- GitHub provides a central location for project documentation, version control, and reproducibility.

The project work was undertaken in the AnalystLab Africa learning and project context, applying an end-to-end analytical approach to a practical business problem.

## Documentation and Reproducibility

The project follows a structured workflow to make the analysis understandable and easier to reproduce.

The repository is organized around the following stages:

1. Data inspection and quality assessment.
2. Data cleaning and preparation.
3. Exploratory data analysis.
4. Data validation.
5. Power BI data modelling.
6. Dashboard development.
7. Business insights and recommendations.

The cleaned datasets are kept separate from the original data, and the analytical process is documented using Jupyter Notebook.

To reproduce the workflow, a user should have access to the source datasets, the relevant Python environment and libraries, and Power BI Desktop to open and explore the dashboard.

## Screenshots / Visual Examples

The Power BI dashboard consists of four pages:

### 1. Airbnb Market Overview

Presents the overall listing distribution across cities, room types, and property types, together with key market-level indicators.

![Airbnb Market Overview](images/airbnb-market-overview.jpeg)

### 2. Pricing and Property Analysis

Examines property pricing and accommodation characteristics, with attention to city-level comparisons and the limitations of the currency information.

![Pricing and Property Analysis](images/pricing-property-analysis.jpeg)

### 3. Host Performance Analysis

Explores host listing portfolios, superhost distribution, identity verification, and host registration trends.

![Host Performance Analysis](images/host-performance-analysis.jpeg)

### 4. Review Activity and Listing Scores

Examines review activity over time and across cities, together with available listing review scores.

![Review Activity and Listing Scores](images/review-activity-listing-scores.jpeg)

## Accuracy, Limitations and Business Usefulness

The project emphasizes accurate interpretation rather than making conclusions that the available data cannot support.

The following limitations should be considered:

**Currency Limitation:** The price field does not identify the currency used for each city. Direct cross-city price comparisons are therefore not reliable without currency information and conversion.

**Missing Host Information:** Host response rate, acceptance rate, and response time fields inspected in the Power BI dataset were empty. These fields were excluded from the dashboard analysis.

**Review Data Limitation:** The Reviews dataset contains review dates and identifiers but does not contain written review comments. Sentiment analysis and qualitative feedback analysis were therefore outside the scope of this project.

**Incomplete Time Period:** The review dataset ends in March 2021. The 2021 annual review count is incomplete and should not be compared directly with complete years.

**No Booking or Occupancy Data:** The datasets do not provide sufficient booking, occupancy, realized revenue, or profit information. Consequently, the project does not claim to measure actual property profitability or occupancy performance.

These limitations are important when using the findings to support business decisions. Additional data would be required to answer questions involving demand, revenue, profitability, and operational performance.

## Conclusion

The Airbnb Market Intelligence project demonstrates an end-to-end data analytics workflow, from understanding a business problem and inspecting datasets to cleaning, validating, analysing, modelling, and communicating findings through interactive Power BI dashboards.

The analysis covered **279,712 listings across 10 cities, 182,024 unique hosts, and more than 5.37 million review records**.

Key findings included the dominance of entire apartments, the high proportion of hosts managing a single listing, differences in listing distribution across cities, and changes in review activity over time.

The project also highlighted the importance of data quality and analytical limitations. In particular, missing host information, unavailable currency identifiers, and the absence of written review comments affected the scope of conclusions that could be drawn.

Through this project, I strengthened my practical experience in Python, Pandas, Jupyter Notebook, data validation, data modelling, DAX, and Power BI dashboard development.

Most importantly, the project reinforced that effective data analysis is not only about producing charts or calculating metrics. It involves understanding the business problem, ensuring the accuracy of the data, selecting appropriate methods, interpreting findings responsibly, and communicating recommendations that are useful to decision-makers.

