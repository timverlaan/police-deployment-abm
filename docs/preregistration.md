# Preregistration: What is the effect of police surveillance strategies on police emergency response times? An agent-based modeling investigation

> Verbatim copy of the OSF Preregistration by Tim Verlaan, Daniel Birks and Rob van der Mei, registered on 2024-06-14.  
> Authoritative version: [doi.org/10.17605/OSF.IO/A2QR7](https://doi.org/10.17605/OSF.IO/A2QR7) (project page: [osf.io/yrwdp](https://osf.io/yrwdp)).  
> Copied here so the plan sits next to the model it describes. Layout was converted to Markdown; the text is unchanged.

Terminology: the published article calls the three strategies *random patrol*, *stationary deployment* and *last location deployment*; this preregistration calls them undirected patrol, stationary and static surveillance.

## Study information

### Hypotheses

Stationary surveillance yields better response times than undirected patrol surveillance operationalized as lower average response time, higher percentage fast responses (i.e. < 3 minutes)  and lower percentage late responses (i.e. > 13 minutes).

Static surveillance yields better response times than undirected patrol surveillance operationalized as lower average response time, higher percentage fast responses (i.e. < 3 minutes1) and lower percentage late responses (i.e. > 13 minutes2).

Stationary surveillance yields better response times than static surveillance operationalized as lower average response time, higher percentage fast responses (i.e. < 3 minutes1)  and lower percentage late responses (i.e. > 13 minutes2).

As police capacity increases, operationalized as the number of virtual police response units serving each Basisteam, the relative difference in average response time, percentages of fast responses and percentages late responses between stationary -, static -, and undirected patrol surveillance decreases.

As the rank of urbanization of the Basisteams increase, operationalized, as the Basisteams relative rank based on its street length in meters per square kilometers, the relative difference in average response time, percentages fast responses and percentages late responses between stationary -, static -, and undirected patrol surveillance decreases.

As call volume increases, operationalized as high call volume shift or normal call volume shift, the relative difference in average response time, percentages of fast responses and percentages late responses between stationary -, static -, and undirected patrol surveillance decreases.

## Design plan

### Study type

Experiment - A researcher randomly assigns treatments to study subjects, this includes field or lab experiments. This is also known as an intervention experiment and includes randomized controlled trials.

### Blinding

No blinding is involved in this study.

### Additional blinding

Irrelevant; the virtual agents will not be influenced by any potential biasing effect normally prevented by blinding.

### Study design

This study utilizes an agent-based modeling (ABM) approach to simulate police response strategies and assess their impact on response times. The design of the study is a factorial, repeated measures design with randomization incorporated through multiple simulation runs. The study explores three primary surveillance strategies across different levels of police capacity, and analyses are performed for each combination.

### Randomization

This study involves the use of agent-based models (ABMs) to simulate police response strategies, which includes inherent randomization processes within the simulation environment. Below are the specific details on how randomization will be implemented:

Randomization Method  
Random Seed: To ensure reproducibility and account for stochastic variability, each simulation run will use a different random seed.  
Specification: A set of random seeds ranging from 1 to 10 will be used, ensuring that each run is unique while allowing for consistent replication of results.  
Implementation: The random seed will be specified in the ABM settings for each simulation run.

## Sampling plan

### Existing data

Registration prior to creation of data

### Explanation of existing data

Limited Data Access and Observations  
Thus far, only a minimal fraction of the simulations has been executed. Specifically, we have run 1/12 of the duration of 1% of the total models intended for the study. This limited execution was necessary to test the technical setup, ensure the robustness of the ABM implementation on a High-Performance Cluster and assess the validity of the output data of the model.

### Data collection procedures

Data Source and Collection  
The data for this study is obtained from the Dutch Police and covers the entire District Utrecht-Oost for the year 2019. The data is organized into two data frames:

Incident Data: This data frame includes information about individual incidents, such as incident ID, dispatch ID, call sign, incident start timestamp, incident closure type, incident priority level, and coordinates (X and Y).  
Dispatch Data: This data frame includes information about police dispatch activities, such as incident ID, dispatch ID, timestamp, and status (dispatched, on-way, arrived, cleared).  
Inclusion and Exclusion Criteria  
To ensure the quality and relevance of the data for our agent-based model (ABM), we apply the following inclusion and exclusion criteria during preprocessing:

Inclusion Criteria:

Incidents that required a physical dispatch.  
Incidents handled by standard police response units (e.g., police cars or vans).  
Exclusion Criteria:

Incidents initiated by the police (proactive policing).  
Incidents resolved without a physical dispatch (e.g., handled over the phone or false alarms).  
Dispatches by non-standard response units (e.g., helicopters, military police).  
Dispatches occurring during the hour of daylight-saving time change (2019-10-27 02:00:00 to 03:00:00).  
Dispatches without a "cleared" timestamp.  
Dispatches with a duration of less than 5 minutes or more than 8 hours.  
Dispatches arriving within 1 minute of being dispatched or where the time between arrival and clearing is less than 1 minute.  
After these filtering steps, the final dataset includes 30,380 incidents and 38,893 individual dispatches.

Data Preprocessing  
The preprocessing steps include filtering to obtain a representative sample of incidents and their dispatches, ensuring data quality and representativeness. Further details and code for the preprocessing are available on our open GitHub repository: https://github.com/timverlaan/abm_patrol.

Due to missing data in the input data, we infer around 10% of the timestamps using the Multiple Imputation by Chained Equations (MICE) method. This process produces 10 datasets. We analyze each dataset 10 times, which contributes to the 100 repetitions per model.

Simulation Environment  
The agent-based model is built in NetLogo 6.2.2. Shapefiles of police districts and Basisteams are obtained from the police, and street network data is retrieved from OpenStreetMap using the OSMnx library. The model simulates police response units traversing these networks, with each tick representing one second in real time.

Agent-Based Model (ABM) as a Data Generating Mechanism  
The ABM serves as a data-generating mechanism, taking the aforementioned preprocessed data as input. The model simulates police response units within the street network, producing output data that mirrors real-world dispatch scenarios.

Experimental Setup  
In each experiment, we alternate the values of the simulation variables: police strategy, police capacity, and random seed. As shown in Table 4 under operationalization, the first two simulation parameters have, respectively, 3 and 10 levels. This results in 3 (surveillance strategies) * 10 (police capacities) = 30 different scenarios. To account for randomness, we run each model 100 times with different random seeds, totaling 30 * 100 = 3000 runs.

**Table 4: Simulation parameters**

| Simulation parameters | Description | Operationalization |
| --- | --- | --- |
| Police surveillance strategy | A navigation strategy for police units not currently responding to a call | Stationary surveillance, undirected patrol surveillance, static surveillance |
| Police capacity | The number of virtual police response units per Basisteam in the simulation | 1-10 (increment: 1) |
| Random seed | Each simulation is run 100 times with a different random seed to account for stochasticity and regression to the mean | 1-100 (increment: 1) |

Model Output Data  
The outcome of each simulation experiment is captured in tabular data, maintaining the same structure as the original GMS data provided by the police. This results in 3000 tabular data frames, structured as follows:

**Table 5: Structure of ABM dispatch level output data**

| Variable | Description |
| --- | --- |
| Call sign | Police call sign |
| Incident ID | Unique incident identifier |
| Dispatch ID | Unique dispatch identifier |
| Timestamp | In ticks (seconds since start 2019) |
| Status | Levels = dispatched, arrived, cleared, canceled |

### Sample size

Sample Size  
The sample size for this study involves the simulation of 30,380 incidents and 38,893 individual dispatches obtained from the Dutch Police for the year 2019. These incidents and dispatches are used as the foundational dataset for the agent-based model (ABM).

Simulation Runs  
Scenarios: The study examines 30 different scenarios, which are combinations of 3 police surveillance strategies and 10 levels of police capacity.  
Repetitions: Each scenario is run 100 times using different random seeds to account for stochastic variability.  
Total Simulations: This results in a total of 30 * 100 = 3000 simulation runs.

Units of Analysis  
Primary Units: Each simulation run generates output data for incidents and dispatches, structured similarly to the original dataset. Therefore, for each of the 3000 simulations, the number of incidents and dispatches analyzed will be the same as the original dataset:  
Incidents: 30,380 per simulation run  
Dispatches: 38,893 per simulation run

Thus, across all simulation runs, the study will analyze:

Total Incidents: 30,380 incidents * 3000 runs = 91,140,000 incidents  
Total Dispatches: 38,893 dispatches * 3000 runs = 116,679,000 dispatches

These extensive simulations allow for a robust examination of the impact of different police surveillance strategies and the moderating effects of urbanization, call volume, and police capacity on police response times.

### Sample size rationale

Sample Size Rationale  
The sample size for this study is determined by both practical constraints and the need for robust statistical analysis to answer the research questions effectively.

Practical Constraints  
The dataset provided by the Dutch Police for the year 2019 includes 30,380 incidents and 38,893 dispatches. This comprehensive dataset offers a realistic and detailed foundation for simulating police response scenarios. By encompassing an entire year, the dataset accounts for all seasonal and periodic effects that influence police dispatch and call volume. This temporal coverage ensures that the simulation results reflect the natural variability and patterns observed throughout the year, providing a robust basis for analyzing the impact of different surveillance strategies on police response times.

Unimpacted by COVID-19: The year 2019 was the last complete year not impacted by the COVID-19 pandemic. This is crucial as the pandemic significantly altered police operations and incident patterns in subsequent years, which could introduce confounding variables if used in the study.

Computational Resources: Running 3000 simulations (30 scenarios * 100 repetitions) is computationally intensive. This number balances the need for thorough exploration of variability and the practical limits of computational time and power.

### Stopping rule

Our data collection procedure involves running simulations using a predefined dataset from the Dutch Police for the year 2019. As such, we have full control over our sample size and the number of simulation runs. Each simulation runs for 31708801 ticks (seconds), corresponding to 365 + 2 days in order to allowing for handling of all calls from 2019.  
We establish the following stopping rule to ensure the rigor and completeness of our analysis:

Pre-Specified Simulation Runs  
Total Simulations: We will run a total of 3000 simulations, consisting of 30 different scenarios (3 surveillance strategies * 10 levels of police capacity) each repeated 100 times with different random seeds to account for stochastic variability.  
Stopping Conditions  
Completion of Pre-Specified Runs: Data collection (i.e., running simulations) will terminate once all 3000 simulation runs are completed.

Technical Issues: If technical issues arise that prevent the completion of all simulation runs, we will troubleshoot and attempt to rerun the affected simulations. If rerunning is not feasible, we will report the number of completed runs and assess the impact on the results.

Interim Analysis for Stochasticity: During the simulation process, if we observe that there is insufficient stochastic variability in the results for the static and stationary surveillance strategies, we will terminate these runs before reaching the 100 model runs.

## Variables

### Manipulated variables

This study involves manipulating several key variables within the agent-based model (ABM) to investigate their impact on police response times. The manipulated variables and their levels are as follows:

1. Police Surveillance Strategy  
Description: This variable represents different strategies that police units employ when not responding to active calls.

Levels:  
Stationary Surveillance: Police units return to a predetermined optimal coverage position when not responding to incidents.  
Undirected Patrol Surveillance: Police units move randomly within their jurisdiction when not responding to incidents.  
Static Surveillance: Police units idle at the location of their most recently handled incident when not responding to new calls.

2. Police Capacity  
Description: This variable represents the number of virtual police response units available per Basisteam in the simulation.  
Levels:  
1 unit  
2 units  
3 units  
4 units  
5 units  
6 units  
7 units  
8 units  
9 units  
10 units

3. Random Seed  
Description: This variable ensures variability in the simulations by using different random seeds for each run.

Levels: Seeds ranging from 1 to 10

Each combination of these manipulated variables forms a unique scenario in the simulation. With 3 surveillance strategies and 10 levels of police capacity, there are 30 unique scenarios. Each scenario is repeated 100 times using different random seeds to account for stochastic variability, resulting in a total of 3000 simulation runs.

These manipulated variables are carefully chosen to explore their individual and combined effects on police response times, providing comprehensive insights into how different operational strategies and resource levels can impact police effectiveness in emergency response situations.

### Measured variables

The outcome of each simulation experiment is captured in tabular data, maintaining the same structure as the original GMS data provided by the police. The following variables are directly measured and output by the model:

Model Output Data  
The model produces output data for each simulation run in the following format:

**Table 5: Structure of ABM Dispatch Level Output Data**

| Variable | Description |
| --- | --- |
| Call sign | Police call sign |
| Incident ID | Unique identifier for each incident |
| Dispatch ID | Unique identifier for each dispatch |
| Timestamp | Time recorded in ticks (seconds since start of the year 2019) |
| Status | Status of the dispatch (Levels: dispatched, arrived, cleared, canceled) |

These variables capture the detailed activities of police units as they respond to incidents within the simulation environment. The specific variables included are:

### Indices

In this study, we will calculate several indices to analyze police response times and evaluate different surveillance strategies. These indices will be calculated for each strategy and for each police capacity level (1 to 10 units per Basisteam).

Response Time  
Description: Measures the time taken for the first responder to arrive at the scene, including potential queue time.  
Calculation: Average response time for each strategy and police capacity level.

Percentage of Fast Responses  
Description: Proportion of incidents where the response time is less than 3 minutes.  
Calculation: Percentage of fast responses for each strategy and police capacity level.

Percentage of Late Responses  
Description: Proportion of incidents where the response time is more than 13 minutes.  
Calculation: Percentage of late responses for each strategy and police capacity level.

These indices will help us compare the performance of different surveillance strategies under various conditions.

## Analysis plan

### Statistical models

Descriptive Statistics  
Initially, we will use descriptive statistics to visualize the relationships between police capacity, response time, percentage of fast responses, and percentage of late responses. Specifically, I will create line and point plots with the following specifications:

X-Axis: Police capacity (number of units per Basisteam).  
Y-Axis: Dependent variables (response time, percentage of fast responses, percentage of late responses).  
Lines and Points: Separate lines and points for each surveillance strategy (Stationary, Undirected Patrol, Static).  
Subplots: Separate plots for each Basisteam.  
Data Splitting: The data will be split based on normal and high call volume shifts. Hypotheses will be tested based on normal call volume shifts.

Hypotheses Testing with Descriptive Statistics

The hypotheses will be visually examined through the descriptive plots. If the hypotheses are not falsifiable through descriptive statistics, multiple regression models will be employed for more rigorous testing.

### Transformations

Recoding  
Call Volume: The call volume variable will be categorized into normal and high call volumes.  
Original Variable: Number of calls per shift  
Recoding Scheme:  
Normal: if the number of calls is below the 95th percentile value  
High: if the number of calls is above the 95th percentile value

Potential Transformations  
Depending on the relationships observed in the descriptive statistics, some variables might be transformed prior to inclusion in regression models. The transformations will aim to meet the assumptions of regression analysis, improve model fit, and interpretability. Below are potential transformations that may be applied:

### Inference criteria

Descriptive Statistics  
Standard Error of the Mean (SEM): For descriptive statistics, we will use the standard error of the mean to quantify the variability of the sample mean estimates. SEM will be reported alongside mean values in descriptive analyses.

Hypothesis Testing  
P-values: The primary criterion for statistical inference in regression analyses will be p-values.  
Significance Level:α = 0.05: A p-value less than 0.05 will be considered statistically significant. This indicates that there is less than a 5% probability that the observed results are due to chance.

Model Fit  
Adjusted R-squared: This will be used to evaluate the goodness-of-fit for regression models. A higher adjusted R-squared value indicates a better fit.

### Data exclusion

Criteria for Exclusion  
To ensure the robustness and external validity of our analysis, we will apply the following exclusion criteria:

High Volume Shifts: For the falsification of hypotheses, we will exclude dispatches to calls that occur during high volume shifts. High volume shifts are defined as those where the number of calls exceeds the 95th percentile of the distribution of call volumes. These shifts are excluded because they are less representative of the typical operational environment and, therefore, less generalizable to a laissez-faire policing context.

Handling Outliers  
We do not exclude outliers in our analysis as we have full control and oversight of the data collection mechanisms. We consider outliers to be an integral part of the data, reflecting the natural variability and important aspects of the policing context.

Data Validation: Prior to analysis, we will validate the dataset to ensure that it meets the required quality standards. This includes checking for missing values, incorrect data entries, and ensuring that all variables are correctly coded.  
Negative Response Times: As part of our data validation process, we will check to ensure that no response times are negative. Negative response times would suggest errors in the data preparation code, and such instances will be corrected to maintain data accuracy.  
Descriptive Statistics: We will generate descriptive statistics for all variables to identify any unusual patterns or anomalies that may indicate underlying data issues.

### Missing data

In the event of incomplete or missing data, we will undertake the following steps to ensure the integrity and robustness of our analysis:

Model Reassessment: If missing data is identified, it may suggest a bug or issue within the model. In such cases, we will reassess the model to identify and correct any underlying issues. This may involve reviewing the model code, input parameters, and assumptions to ensure they are correctly specified and implemented.

Handling Missing Calls in Simulations: There may be instances where some calls are missing from simulations, particularly those with lower police capacity. This could occur if the available police units were unable to handle all the calls that occurred within the simulation timeframe (2019 + 2 days).

### Exploratory analysis

Potential Exploratory Analyses  
While the primary focus of this study is on the specified hypotheses and analyses, we recognize that exploratory analysis can provide valuable insights and generate new hypotheses. Depending on the initial results, we may conduct exploratory analyses to investigate unspecified differences or relationships within the data. The potential areas for exploratory analysis may include:

Additional Interactions: Examining potential interactions between variables that were not initially hypothesized, such as interactions between urbanization rank and call volume or interactions involving other contextual variables.  
Subgroup Analyses: Conducting detailed subgroup analyses to explore variations in response times and other metrics across different geographical areas, times of day, or types of incidents.  
Temporal Patterns: Investigating temporal patterns in the data, such as changes in response times over different periods within the year, or during specific events or conditions.

Approach to Reporting Exploratory Results  
If exploratory analyses are conducted and reported, they will be clearly labeled as exploratory. This distinction will ensure transparency and proper context for interpreting the results. We will detail the exploratory nature of these analyses in any publications or reports, ensuring that they are not conflated with the primary, pre-specified analyses.
