# User Guide

This page walks you through using Gage R&R Companion from start to finish, 
including uploading your data, reading your results, and using the AI chatbot.

## Navigation

When you open the app you land on the Home page. The sidebar on the left gives 
you access to all pages in the application.

- **Home** - The landing page with a quick overview and instructions
- **Gage R&R Analysis** - Where you upload your data and view results
- **Documentation** - In-app documentation
- **Chat with Cornelius** - The AI chatbot assistant

From the Home page you can also navigate using the two buttons at the bottom 
of the page. "Analyze Results" takes you directly to the analysis page and 
"Documentation" takes you to the in-app documentation.

## Preparing Your Data

Before uploading, your data must be formatted correctly as a CSV file. The 
file must contain the following four columns exactly as written.

| Column | Description |
|---|---|
| Operator | The name or ID of the operator who took the measurement |
| Part | The identifier for the part being measured |
| Trial | The trial number for that operator and part combination |
| Measurement | The recorded measurement value |

All fields must be filled in. Empty cells will cause the analysis to fail. 
For detailed formatting requirements for each study type, see the 
[Input File Specifications](input-file-url) page.

If you are unsure how to format your file, the AI chatbot Cornelius can 
generate a properly formatted template for you. See the 
[AI Chatbot Guide](chatbot-guide-url) for more information.

## Running an Analysis

Navigate to the Gage R&R Analysis page using the sidebar or the 
"Analyze Results" button on the Home page.

1. Select your study type from the options available on the page
2. Upload your CSV file using the file upload button
3. Results will generate automatically once the file is uploaded

If your file is not formatted correctly, an error message will appear 
describing the problem. Check the [Input File Specifications](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/Input-File-Specifications) 
page and verify your file before re-uploading. The maximum supported file 
size is 200MB.

## Reading Your Results

Results are organized into four sections on the analysis page.

### Summary Metrics

The first section shows the top-level metrics for your measurement system.

- **%Gage R&R** - The total percentage of variation attributed to the measurement system
- **%Repeatability** - The percentage of variation from the gage itself
- **%Reproducibility** - The percentage of variation from differences between operators
- **%Part-to-Part** - The percentage of variation from actual differences between parts

For guidance on what these values mean and whether your measurement system 
is acceptable, see [Interpreting Your Results](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/Interpreting-Your-Results).

### Interpretation

The interpretation section provides an automatic assessment of your 
measurement system. It displays the following.

- **Gage R&R Status** - Whether the measurement system is acceptable, 
marginal, or unacceptable
- **Root Cause** - The dominant source of variation identified in the data
- **Discrimination** - Whether the gage can distinguish between parts effectively
- **Recommendation** - A suggested course of action based on the results

### Plots

The plots section contains the following charts.

- **X-Bar Control Chart** - Shows the mean measurement per subgroup by operator, 
with control limits displayed as red lines and the overall mean as a dashed line
- **R Control Chart** - Shows the range of measurements per subgroup by operator
- **Operator Measurement Distribution** - Shows the spread of measurements for 
each operator to help identify reproducibility issues
- **Variance Contribution** - A breakdown of how much each source contributes 
to total variation

Each plot has interactive options available by hovering over the chart. You 
can view the data behind the chart as a table, download that table, or expand 
the chart to full screen. To return from full screen, use the same button in 
the top right of the chart.

### Detailed Results

At the bottom of the page there is a collapsible section for detailed results. 
Expanding this section gives you access to the following.

- **ANOVA Table** - The full analysis of variance breakdown
- **Variance Components** - The computed variance for each source
- **Gage R&R Table** - The standard Gage R&R summary table
- **Operator Statistics** - Per-operator summary statistics
- **Metadata and Warnings** - Information about your dataset and any issues 
detected during analysis

## Using the AI Chatbot (Cornelius)

Cornelius is the built-in AI assistant accessible from the sidebar under 
"Chat with Cornelius." He can help you determine which study type is right 
for your situation and generate a properly formatted data collection template 
for you to fill out.

Note that Cornelius currently requires an access token to use. See the 
[AI Chatbot Guide](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/AI-Chatbot-Guide) for full details on how to interact 
with Cornelius and what he can help with.