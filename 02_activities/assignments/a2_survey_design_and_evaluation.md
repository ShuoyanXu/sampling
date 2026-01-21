# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `Employee Turnover in a Tech Company`

Describe the purpose of your survey:
```
The purpose of this survey is to understand why entry- and lower-level employees are leaving the company at high rates and identify changes that could improve job satisfaction and retention.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target Population: All current and recently departed entry- and lower-level employees of the company (within the last 12 months).

Sampling Frame: The company’s HR employee database, including contact information for current employees and exit interview lists for recent departures.

Sampling Units: Individual employees who meet the criteria (entry- and lower-level roles).

Overall Sampling Strategy:
Use stratified random sampling to ensure representation across departments. Create strata by department (e.g., Engineering, Sales, Support, Operations), then randomly sample employees within each stratum. Include both current and recently departed employees to capture a range of perspectives.
```

Your 5-10 question survey:
```
1. How long did you work (or have you worked so far) in your role at the company?
   ○ Less than 3 months
   ○ 3–6 months
   ○ 6–12 months
   ○ More than 12 months

2. How satisfied were you with your overall job experience here?
   ○ Very satisfied
   ○ Somewhat satisfied
   ○ Neutral
   ○ Somewhat dissatisfied
   ○ Very dissatisfied

3. What were the most important factors in your decision to leave (or consider leaving) the company?
   (Select all that apply)
   □ Compensation/pay
   □ Workload or hours
   □ Lack of advancement opportunities
   □ Management/supervision issues
   □ Work culture or team dynamics
   □ Lack of training or support
   □ Other (please specify) __________

4. Did you feel you had adequate training and support for your role?
   ○ Yes
   ○ Somewhat
   ○ No

5. How would you rate the quality of communication from leadership about company direction and expectations?
   ○ Excellent
   ○ Good
   ○ Average
   ○ Poor
   ○ Very poor
   
6. write your question here... (optional)
7. write your question here... (optional)
8. write your question here... (optional)
9. write your question here... (optional)
10. write your question here... (optional)
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1.  Sample type: Stratified probability sample. The survey used a two-phase sampling design. It also employed "rejective sampling" (oversampling) to better target the specific sub-population of volunteers.
2.  Sample size: 16,149 respondents (out of an approximate field sample of 50,000 units).
3.  Target population: All persons aged 15 years and older living in private households in the 10 Canadian provinces.
4.  Sampling frame: The "Frame Service," which combines the list of telephone numbers (landline and cellular) from the Census and administrative sources with the Statistics Canada Dwelling Frame.
5.  Survey mode(s):Electronic Questionnaire (EQ) and Computer Assisted Telephone Interviewing (CATI). This was the first cycle to offer an Internet option.
6.  Timeline: Data collection took place from September 4, 2018, to December 28, 2018.
7.  Response rate: Officially listed as "Not available" in the Statistics Canada General Social Survey Overview (2019) summary table for Cycle 33. (Note: Previous cycles like Cycle 27 had response rates around 46%).
8.  Weights:Bootstrap weights were used. Estimates were weighted to represent the non-institutionalized Canadian population aged 15+.
9.  Data processing: Data underwent processing steps including coding, consistency edits, flow edits (to ensure correct skip patterns), and validity checks.
10. Cleaning, imputation, etc:Imputation was performed using a "nearest neighbor" donor approach for missing data on key variables such as income and volunteering activities.
11. Sources of error: Sampling error (measured by variance/coefficients of variation) and non-sampling error (coverage errors, non-response errors, and measurement errors due to the new self-reporting online mode).
12. Limitations, known biases, etc: The survey excludes residents of the Yukon, Northwest Territories, and Nunavut, as well as full-time residents of institutions and those living on reserves. The retrospective nature (12-month reference period) may introduce recall bias.
13. Link to documentation: https://www150.statcan.gc.ca/n1/en/catalogue/45250011 (User Guide and Documentation) and https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234 (IMDB Record).
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
