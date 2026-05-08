# Interpreting Your Results

This page explains what each metric and interpretation output means and how 
to evaluate whether your measurement system is acceptable. These guidelines 
follow standard Measurement System Analysis (MSA) practices similar to those 
used by Minitab.

## Summary Metrics

The summary metrics section shows four percentages that together describe 
where variation in your measurement system is coming from. All four values 
will always sum to 100%.

| Metric | Description |
|---|---|
| %Gage R&R | The total percentage of variation attributed to the measurement system |
| %Repeatability | The percentage of variation from the gage itself |
| %Reproducibility | The percentage of variation from differences between operators |
| %Part-to-Part | The percentage of variation from actual differences between parts |

A healthy measurement system will have a low %Gage R&R and a high 
%Part-to-Part. This means the majority of variation you are seeing comes 
from real differences between parts rather than from your measurement process.

## Gage R&R Status

The Gage R&R Status is determined by the %Gage R&R value and indicates 
whether your measurement system is fit for use.

| %Gage R&R | Status |
|---|---|
| Less than 10% | Acceptable |
| Between 10% and 30% | Marginal |
| Greater than 30% | Not Acceptable |

An **Acceptable** system is capable and ready for use in production or 
research settings.

A **Marginal** system may be usable depending on the context and the 
importance of measurement precision in your application. Improvement is 
recommended where possible.

A **Not Acceptable** system has too much variation coming from the 
measurement process itself. Using this system to make decisions about parts 
is unreliable and the measurement system should be investigated and improved 
before continuing.

## Overall Status

The overall status message at the top of the interpretation section combines 
your Gage R&R Status and your Part-to-Part discrimination into a single 
summary. There are three possible messages.

| Message | Condition |
|---|---|
| Measurement system acceptable | %Gage R&R is under 10% and %Part-to-Part is above 80% |
| Measurement system conditionally acceptable | %Gage R&R is between 10% and 30%, or Part-to-Part discrimination is moderate |
| Measurement system NOT acceptable | %Gage R&R is above 30% |

## Root Cause

The root cause field identifies which source of variation is dominant in 
your measurement system. This helps direct your improvement efforts.

| Root Cause | Meaning |
|---|---|
| Equipment variation dominates | Repeatability is more than 1.5 times larger than reproducibility, meaning the gage itself is the primary source of measurement variation |
| Operator variation dominates | Reproducibility is more than 1.5 times larger than repeatability, meaning differences in operator technique are the primary source of variation |
| Balanced measurement variation | Neither source strongly dominates the other |

## Discrimination

Discrimination describes how well your measurement system can tell parts 
apart from one another. It is based on the %Part-to-Part value.

| %Part-to-Part | Discrimination |
|---|---|
| Greater than 80% | Good |
| Between 50% and 80% | Moderate |
| Below 50% | Poor |

Poor discrimination often means the parts selected for the study do not 
span a wide enough range of variation. This is a study design issue rather 
than a problem with the gage itself.

## Recommendation

The recommendation is generated automatically based on the root cause and 
discrimination results. There are four possible recommendations.

**If equipment variation dominates:**
Investigate instrument precision, calibration procedures, and fixture 
stability.

**If operator variation dominates:**
Standardize the measurement procedure and retrain operators to ensure 
consistent technique.

**If discrimination is poor:**
Select parts that span the full expected range of process variation.

**If the measurement system is generally acceptable:**
No action is required. The measurement system is performing well.

## A Note on These Thresholds

The thresholds used by Gage R&R Companion follow widely accepted MSA 
guidelines. However, acceptable thresholds can vary depending on your 
industry, application, and the consequences of measurement error. In 
regulated or safety-critical settings, always have results reviewed by 
a qualified quality engineer.