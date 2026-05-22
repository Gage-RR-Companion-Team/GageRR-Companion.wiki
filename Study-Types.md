# Study Types

Gage R&R Companion supports four study types, each designed for a different 
measurement system scenario. Choosing the right study type is critical to 
getting meaningful results. If you are unsure which study type fits your 
situation, the AI chatbot Cornelius can help you decide. See the 
[AI Chatbot Guide](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/AI-Chatbot-Guide) for more information.

## Crossed Gage R&R

In a crossed study, every operator measures every part, and every part is 
measured multiple times by each operator. This is the most common study type 
and is the right starting point for most users.

**When to use it:**
- The parts are non-destructive and can be re-measured
- You have a relatively small number of parts and operators
- You want to isolate and quantify both repeatability and reproducibility
- You want to assess whether there is an interaction between operators and parts

## Nested Gage R&R

In a nested study, parts are not shared across operators. Each operator 
measures a unique set of parts. This means operator and part effects cannot 
be fully separated the way they can in a crossed study, but it reflects 
real-world scenarios where having multiple operators measure the same part 
is not practical.

**When to use it:**
- Parts are destructive or consumed during measurement, such as in tensile 
testing or chemical analysis
- Parts cannot be passed between operators due to handling, contamination, 
or traceability concerns
- Each operator works with their own distinct batch or sample of parts
- A crossed design is logistically not feasible

## Type 1 Gage Study

A Type 1 study is a simplified, single-operator study used to evaluate only 
the gage itself, specifically its bias and repeatability, independent of 
operator influence. It is typically run as a preliminary study before 
committing to a full Gage R&R.

**When to use it:**
- You want to qualify a new piece of measurement equipment before deploying it
- You need to understand the inherent capability and bias of the gage alone
- You are performing an initial screening before a full crossed or nested study
- Only one operator is available or operator variation is not a concern

## Expanded Gage R&R

An expanded study builds on the crossed design by incorporating additional 
sources of variation beyond operators and parts. This could include factors 
like different fixtures, environmental conditions, measurement locations, or 
time periods. It follows a structured ANOVA approach with an extended factor 
model.

This study type is intended for users who are already experienced with 
measurement systems analysis and have a clear understanding of the additional 
factors they are introducing into the model. If you are not sure whether you 
need an expanded study, you most likely do not. Start with a crossed study 
instead.

**When to use it:**
- You suspect significant variation from sources beyond the operator or gage
- You need to evaluate a measurement system across multiple sites, shifts, 
or setups
- You want a comprehensive picture of all factors contributing to measurement 
variation
- You have a strong working knowledge of ANOVA-based measurement system analysis

## Not Sure Which to Use?

If you are unsure which study type fits your situation, describe your 
measurement setup to Cornelius, the built-in AI chatbot, and he will 
recommend the most appropriate study type for you. See the 
[AI Chatbot Guide](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/AI-Chatbot-Guide) to get started.