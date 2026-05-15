# Statistical Methodology

This page documents the statistical methods and formulas used by Gage R&R 
Companion for each study type. The calculations follow standard Measurement 
System Analysis (MSA) guidelines consistent with Minitab and JMP.

## Crossed Gage R&R

### Study Design

A crossed study uses a two-factor ANOVA with replication where Part and 
Operator are the two factors and Trial is the replication index. Every 
operator measures every part, producing a fully crossed design.

The study is defined by three counts:

- a = number of operators
- p = number of parts
- r = number of trials per operator-part combination
- N = total number of measurements (a x p x r)

### ANOVA Table

The ANOVA table partitions the total variation into four sources.

| Source | Degrees of Freedom |
|---|---|
| Part | p - 1 |
| Operator | a - 1 |
| Part x Operator | (p - 1)(a - 1) |
| Repeatability | a x p x (r - 1) |
| Total | N - 1 |

Sums of squares are computed as follows, where x-bar denotes the grand 
mean, x-bar_p denotes the part mean, x-bar_o denotes the operator mean, 
and x-bar_po denotes the cell mean for a given part-operator combination.

```
SS_Part         = r * a * sum((x-bar_p - x-bar)^2)

SS_Operator     = r * p * sum((x-bar_o - x-bar)^2)

SS_Interaction  = r * sum((x-bar_po - x-bar_p - x-bar_o + x-bar)^2)

SS_Repeatability = SS_Total - SS_Part - SS_Operator - SS_Interaction

SS_Total        = sum((x_i - x-bar)^2)
```

Mean squares are computed by dividing each sum of squares by its degrees 
of freedom.

### Variance Components

Variance components are estimated from the mean squares using the following 
formulas. Negative estimates are set to zero.

```
sigma^2_repeatability = MS_repeatability

sigma^2_interaction   = max((MS_interaction - MS_repeatability) / r, 0)

sigma^2_operator      = max((MS_operator - MS_interaction) / (p * r), 0)

sigma^2_part          = max((MS_part - MS_interaction) / (a * r), 0)
```

Derived components:

```
sigma^2_reproducibility = sigma^2_operator + sigma^2_interaction

sigma^2_gage_rr         = sigma^2_repeatability + sigma^2_reproducibility

sigma^2_total           = sigma^2_gage_rr + sigma^2_part
```

### Summary Metrics

Each variance component is expressed as a percentage of total variation.

```
%Gage R&R       = (sigma^2_gage_rr / sigma^2_total) * 100

%Repeatability  = (sigma^2_repeatability / sigma^2_total) * 100

%Reproducibility = (sigma^2_reproducibility / sigma^2_total) * 100

%Part-to-Part   = (sigma^2_part / sigma^2_total) * 100
```

---

## Nested Gage R&R

### Study Design

A nested study is used when parts cannot be shared across operators. Each 
operator measures a unique set of parts, so parts are nested within 
operators. There is no Part x Operator interaction term because each 
part is only measured by one operator.

The study is defined by:

- a = number of operators
- p = number of parts per operator
- r = number of trials per part
- N = total number of measurements (a x p x r)

### ANOVA Table

The nested ANOVA table partitions variation into three sources.

| Source | Degrees of Freedom |
|---|---|
| Operator | a - 1 |
| Part(Operator) | a x (p - 1) |
| Repeatability | a x p x (r - 1) |
| Total | N - 1 |

Sums of squares are computed as follows, where x-bar_o denotes the 
operator mean and x-bar_op denotes the mean for a part nested within 
a given operator.

```
SS_Operator      = r * p * sum((x-bar_o - x-bar)^2)

SS_Part(Operator) = r * sum over operators of sum((x-bar_op - x-bar_o)^2)

SS_Repeatability = SS_Total - SS_Operator - SS_Part(Operator)
```

### Variance Components

```
sigma^2_repeatability = MS_repeatability

sigma^2_part          = max((MS_part(operator) - MS_repeatability) / r, 0)

sigma^2_operator      = max((MS_operator - MS_part(operator)) / (p * r), 0)
```

There is no interaction term in a nested design. Reproducibility is 
operator variation only.

```
sigma^2_reproducibility = sigma^2_operator

sigma^2_gage_rr         = sigma^2_repeatability + sigma^2_reproducibility

sigma^2_total           = sigma^2_gage_rr + sigma^2_part
```

Summary metrics are computed the same way as for the crossed study.

---

## Type 1 Gage Study

### Study Design

A Type 1 study evaluates a single operator measuring a single reference 
part repeatedly. It quantifies the bias and repeatability of the gage 
itself. The study requires a known reference value for the part being 
measured and the total tolerance of the measurement system.

At least 25 measurements are recommended for reliable results. A minimum 
of 5 is required.

### Core Statistics

Given n measurements with values x_i:

```
X-bar = mean of all measurements

S     = sample standard deviation (ddof = 1)

SV    = 6 * S  (study variation, representing 99.73% of the distribution)

Bias  = X-bar - X_m  (where X_m is the known reference value)
```

### Bias Significance Test

A two-sided t-test is used to determine whether the bias is statistically 
significant.

```
t = Bias / (S / sqrt(n))

p-value = 2 * P(T > |t|) with n - 1 degrees of freedom
```

A small p-value indicates that the bias is unlikely to be due to chance 
and the gage may need calibration.

### Capability Indices

Two capability indices are computed using the total tolerance and a 
threshold K, which defaults to 20% of tolerance.

```
C_g  = ((K / 100) * tolerance) / SV

C_gk = (((K / 200) * tolerance) - |Bias|) / (SV / 2)
```

C_g measures the repeatability capability of the gage independent of 
bias. C_gk incorporates bias into the capability assessment. Both indices 
should be greater than 1.33 for an acceptable measurement system.

### Variation Metrics

```
%Var (Repeatability)         = (SV / tolerance) * 100

%Var (Repeatability + Bias)  = 20 / C_gk
```

---

## Expanded Gage R&R

### Study Design

The expanded study extends the crossed design to incorporate additional 
sources of variation beyond operators and parts, such as fixtures, 
measurement sites, shifts, or environmental conditions. These additional 
factors can be treated as fixed or random effects.

The expanded study uses a mixed effects model rather than a simple 
two-factor ANOVA. Parts are treated as a random grouping variable and 
additional factors are incorporated through variance components formulas.

### Variance Components

Random effect variance components are extracted directly from the mixed 
effects model output. The residual variance from the model serves as the 
repeatability estimate.

```
sigma^2_repeatability = residual variance from mixed model

sigma^2_part          = variance of the part random effect (floored at 0)

sigma^2_other         = variance components for each additional random factor
                        (floored at 0)
```

For fixed effects, variability is estimated as the variance of the 
factor-level means.

```
sigma^2_fixed_factor = variance of group means for that factor (ddof = 1)
```

Sources are then classified by role. Repeatability is the gage variation. 
Part-to-part captures variation from parts. Everything else contributes 
to reproducibility.

```
sigma^2_reproducibility = sum of all non-repeatability, non-part components

sigma^2_gage_rr         = sigma^2_repeatability + sigma^2_reproducibility

sigma^2_total           = sigma^2_gage_rr + sigma^2_part
```

Note that the expanded study is intended for users with a strong working 
knowledge of measurement systems analysis and mixed effects modeling. 
Results should be interpreted carefully and reviewed by a qualified 
engineer in regulated settings.

---

## Operator Statistics

For all multi-operator study types, per-operator diagnostics are computed 
to help identify individual operator inconsistencies. The following 
statistics are reported for each operator.

| Statistic | Formula |
|---|---|
| Count | Number of measurements by that operator |
| Mean | Average measurement value |
| StdDev | Sample standard deviation (ddof = 1) |
| Min | Minimum recorded value |
| Max | Maximum recorded value |
| Range | Max - Min |
| CV% | (StdDev / Mean) x 100 |

A high coefficient of variation for a specific operator relative to others 
may indicate inconsistent measurement technique and is worth investigating.

---

## General Notes

Negative variance component estimates can occur when mean squares do not 
follow expected relationships due to sampling variability. Gage R&R 
Companion sets all negative variance estimates to zero, consistent with 
standard practice in Minitab and JMP.

All calculations assume balanced datasets where every operator measures 
the same number of parts and every part is measured the same number of 
times. Results from unbalanced datasets will still be computed but may 
be less reliable.