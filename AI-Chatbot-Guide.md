# AI Chatbot Guide

Cornelius is the built-in AI assistant for Gage R&R Companion. He is 
designed to help you navigate measurement systems analysis, recommend the 
right study type for your situation, and generate data collection templates 
for you to fill out.

## Accessing Cornelius

Cornelius is accessible from the sidebar under "Chat with Cornelius." He 
runs as a separate page from the analysis tool.

## Setup Requirements

Cornelius requires a Hugging Face API token to operate. Without a token 
configured, the chatbot will not respond. If you are setting up the 
application yourself, you will need to add your token to the 
`.streamlit/secrets.toml` file in the project directory.

```toml
HUGGINGFACE_API_TOKEN = "your_token_here"
```

You can obtain a free token by creating an account at 
[huggingface.co](https://huggingface.co) and generating an access token 
from your account settings. You will also need to accept the terms for the 
Gemma model on Hugging Face before your token will work with Cornelius.

## What Cornelius Can Help With

Cornelius is focused on measurement systems analysis guidance. He can help 
with the following.

**Study type recommendations** - Describe your measurement setup to 
Cornelius and he will recommend the most appropriate study type. Tell him 
how many operators you have, how many parts, how many trials, and whether 
your parts are destructive or non-destructive.

**Study type explanations** - Ask Cornelius to explain the difference 
between study types or when to use a particular one.

**Template generation** - Ask Cornelius for a template and he will generate 
a downloadable Excel file formatted correctly for your study type. Tell him 
your study type and what measurement you are recording and he will produce 
the file. Templates are available for Crossed, Nested, and Type 1 studies.

**Results interpretation** - Paste or describe your results and Cornelius 
can help you understand what they mean.

**General Gage R&R questions** - Ask practical questions about measurement 
system analysis and Cornelius will answer based on MSA guidelines.

## What Cornelius Cannot Help With

Cornelius is scoped specifically to measurement systems analysis. He is not 
a general purpose assistant. He will not generate Markdown tables in place 
of a proper downloadable template, and he does not have access to your 
uploaded data or your analysis results directly.

Expanded study templates are not currently available through Cornelius. If 
you need an expanded study template, refer to the 
[Input File Specifications](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/Input-File-Specifications) page to build your file manually.

## Getting a Study Type Recommendation

To get the most accurate recommendation from Cornelius, include the 
following in your message.

- How many operators will be taking measurements
- How many parts will be measured
- How many repeated trials per operator per part
- Whether the parts are destructive or non-destructive during measurement

Example message:

> "I have 2 operators, 10 parts, and each operator will measure each part 
> 3 times. The parts are non-destructive. What study type should I use?"

Cornelius will recommend a study type and explain the reasoning behind it.

## Getting a Template

To request a template, tell Cornelius the study type you need and the name 
of the measurement you are recording. The app will generate a downloadable 
Excel file with the correct column headers for your study type.

Example message:

> "Can you generate a crossed study template for measuring shaft diameter?"

If you do not specify a study type or measurement name, Cornelius will ask 
you for that information before generating the file.

### Template Column Headers by Study Type

| Study Type | Columns |
|---|---|
| Crossed | Operator, Part, Trial, Value |
| Nested | Operator, Part, Trial, Value |
| Type 1 | One column named after your measurement |

## Conversation History

Cornelius retains the last 8 messages of your conversation when forming his 
responses, so you can have a back and forth dialogue without needing to 
repeat yourself every message. Starting a new session will clear his memory 
of the previous conversation.