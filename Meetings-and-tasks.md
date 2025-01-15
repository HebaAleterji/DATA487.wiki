# First Meeting

## 29 November 2024

- We created the repository structure.

### Tasks for Heba

1. **Update Documentation**
   - Update the `DESCRIPTION` file and all the `README.md` files.

2. **Summarize Key Literature**
   - Review and summarize the arXiv article with a focus on datasets. **Always prefer already published articles**
   - Identify datasets related explicitly to financial time series, emphasising exchange rates.
   - Justify focusing on exchange rates:
      1. **Temporal Dynamics**: Exchange rates display patterns such as trends, seasonality, and volatility, making them suitable candidates for time series clustering.
      2. **Economic Significance**: Clustering exchange rates enables grouping currencies with similar economic or market characteristics, supporting informed decision-making.


3. **Dataset Preparation**
   - Upload the selected datasets to the repository.

4. **Quarto Document Creation**
   - Upload the Quarto document in a book format with the following chapters:
     - **Introduction**:
       - Overview of time series, including its history and key landmarks.
       - Include references to foundational books:
         - *Brockwell, P. J., & Davis, R. A. (1991). Time Series: Theory and Methods (2nd ed.). Berlin: Springer-Verlag.*
         - *Box, G. E. P., Jenkins, G. M., & Reinsel, G. C. (1994). Time Series Analysis: Forecasting and Control (3rd ed.). Englewood Cliffs: Prentice.*
       General objectives: Develop confidence in using time series by focusing on their processing, visualisation, and analysis. We will not invest much time in data wrangling and forecasting.
       - Specific objectives: 
           - Write a book on those topics using Quarto, striving for reproducibility. 
           - Plots will be produced inside the QMD file whenever possible rather than loading a predefined PDF file.
           - Know R packages that support time series clustering: 
               1. Come up with a small set o criteria for inclusion and exclusion
               1. Select the packages available at https://cran.r-project.org/web/views/TimeSeries.html
               1. Provide your own categorisation of the selected packages
               1. Describe them briefly, and decide which ones you will use
           - Tests clustering techniques that are already available
     - **Methodology**:
       - Platform: R, R Markdown, Quarto.
       - Detailed description of datasets.
       - Code: Explanation of the code to be developed and reused.
       - Basics of clustering techniques, referencing:
         - *Kaufman, L., & Rousseeuw, P. J. (2005). Finding Groups in Data: An Introduction to Cluster Analysis. New York: Wiley & Sons.*
     - **Results**:
       - Analysis outcomes and visualizations.
     - **Conclusions**:
       - Key insights and future directions.

5. **Review Time Series Packages in R**
   - Focus on packages that support clustering techniques.
   - Explore those that specialize in time series processing and visualization, working backward from clustering-focused packages.

## 9 January 2025

* Study silhouettes from Kaufman & Rousseeuw (2005), their definition, visualisation, interpretation, and use as a criterion for selecting clustering


## 15 January 2025

- Progress with the report.
- targets package.
- Feature extraction ~ Dimensionality reduction.
- Study k-medoids.
- Study distances between points, point to cluster, between clusters. justify why, how it will be used.
- write all experiments. 
- 


