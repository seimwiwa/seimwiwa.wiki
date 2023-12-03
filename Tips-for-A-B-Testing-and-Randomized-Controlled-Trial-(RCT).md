## 3 Steps for doing A/B Testing

### Step 1: Preparation

* Set clear and specific objectives in line with the SMART criteria.

* Ensure hypotheses are logical and can provide feedback to project goals.

* Establish criteria for effective detection of causal effects, including inclusion and exclusion criteria.

* Determine the optimal timing, sequence, and methods for the A/B Testing.

* Gather sufficient historical information to ensure that the experiment details are concrete and the experimental environment is clean.

### Step 2: Observation and Reporting During the Testing

* Conduct checks on the experiment's status to avoid unexpected reactions.

* Refrain from prematurely peeking at experiment results and making judgments using unsuitable methods.

* Set reasonable criteria for early termination or withdrawal of the experiment.

### Step 3: Analysis

* First confirm counter metrics, with a particular focus on data validations. This includes addressing issues like Incompliance, ensuring the random allocation is sufficiently balanced to distribute different characteristics across groups, and considering Loss to Follow-Up.

* In addition to reporting ATE, it's also important to pay attention to CATE when controlling for other effect modifiers.

* Describe the responses to intermediator.

## Determining the Minimum Detectable Effect

* Reference historical A/B Testing data, ensuring the acquisition of 'No Treated' information as a Benchmark.

* Set the minimum detectable effect **based on cost**, i.e., the minimal growth required to **prevent a negative ROI**.

## Methods to Reduce Sample Size

* Implement the [CUPED](https://www.exp-platform.com/Documents/2013-02-CUPED-ImprovingSensitivityOfControlledExperiments.pdf) method, incorporating historical features to reduce Variance.

* Use [Meta Analysis](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3609745/) to confirm **low heterogeneity** among Sub-Group CATEs (Conditional Average Treatment Effects).

## Solutions for Experiment Contamination and Incompliance Issues

When some of the experimental group samples are not correctly assigned to the experiment and do not receive the intervention, or when a part of the control group accidentally receives the intervention, or if both of above cases occur, this is known as an Incompliance issue.

* Clearly define the causes and impacts of Incompliance.

* Measure and compare ITT (Intent-to-Treat), AT (Average Treatment), and PC (Per Protocol) effects.

* Apply Instrumental Variable (IV) methods.

## Methods for Setting A/B Testing Metrics:

* Define Goal, Driver, and Counter Metrics.

* Metrics that can reflect the impact of the intervention are usually **Driver Metrics**.

* Metrics that are more lagging in relation to the intervention are less likely to reflect the experiment's effectiveness; **Goal Metrics** are typically more lagging.

* Counter Metrics should not only consider the intuitive negative impacts and the quality of the experiment, but should also be supported by a certain level of evidence, including qualitative feedback, to aid in identification.

## When Applying A/B Testing Is Not Practical:

* Costs, risks, implementation difficulties, and ethical considerations can make A/B Testing hard to do.

* Direct A/B Testing is not the only method to verify causal effects. Depending on the required level of evidence for the project, methods like Propensity Score Matching, Inverse Probability Weighting, or Instrumental Variables can be chosen. There are also other complex machine learning methods for causal inference that can be considered.

* In situations where a high level of evidence quality is needed, it's important to consider using Strong Instrumental Variables in an Encouragement Program.

## Trust or Adjust P-Values

* P-values can be inaccurate (false positives).

* The P-value should not be the sole indicator of experimental success; relying only on P-values can lead to [missing other valuable information](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4061362/).

* When examining P-values, it's important to also consider the responses of subgroups, and whether leading indicators (or intermediator) related to the experimental metrics also reflect the effects of the intervention.

* If the P-value is sufficiently small but there are no leading indicators to substantiate the intervention's impact, it may be better to doubt the success of the experiment.