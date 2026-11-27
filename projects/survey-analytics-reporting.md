---
layout: default
title: Survey Analytics & Automated Reporting
permalink: /projects/survey-analytics-reporting/
description: A reusable R-based pipeline for multi-country stakeholder survey analysis and automated reporting.
---

[← Back to portfolio]({{ '/' | relative_url }})

# Survey Analytics & Automated Reporting

*R · R Markdown · Statistical Analysis · Survey Research · Data Visualization · Reporting Automation*

A reusable analytical workflow for multi-country stakeholder surveys, from online and paper responses to statistical workbooks and editable PowerPoint reports.

[View Source Code on GitHub](https://github.com/qixue92/survey-analytics-reporting-pipeline)

## The problem

Survey programs need consistent analysis even when questionnaires, stakeholder groups, and historical variable names differ across countries. Rebuilding each report separately makes those differences harder to manage and routine updates harder to repeat.

This project brings data preparation, questionnaire mapping, analysis, and reporting into a connected R workflow. Country-specific settings accommodate differences in survey instruments while the core analytical steps remain reusable.

## From responses to reports

**Online and paper responses → Cleaning and quality checks → Questionnaire mapping → Statistical and qualitative analysis → Excel workbooks and editable PowerPoint reports**

Seven source files form a staged R workflow covering data preparation, instrument processing, descriptive analysis, stakeholder comparisons, historical comparisons, qualitative responses, and report generation. Excel workbooks and PowerPoint reports are separate outputs: the report draws on analytical objects from the same R session, rather than reading the exported Excel files. Open-ended responses can also be prepared for optional translation.

## What the project demonstrates

- **Data engineering:** cleaning, recoding, and combining responses from different collection methods, with checks before analysis.
- **Statistical analysis:** descriptive results, stakeholder comparisons, statistical tests, and comparisons across survey years.
- **Research methodology:** mapping questions and respondent classifications so comparisons reflect the intended populations and comparable measures.
- **Reporting automation:** carrying analytical results into structured Excel workbooks and editable PowerPoint charts and reports.

## Outputs and implementation

The workflow is designed to produce cleaned datasets, descriptive tables, stakeholder and historical comparison workbooks, structured qualitative responses, and presentation reports. It uses R and R Markdown with packages including tidyverse, readxl, openxlsx, haven, officer, and mschart.

A [synthetic data-preparation example](https://github.com/qixue92/survey-analytics-reporting-pipeline/blob/main/examples/run_demo.R) has passed 11 checks; this verifies data preparation only, not the full analytical appendices or PowerPoint reporting workflow.

This is a personal portfolio project. The public repository contains source code and documentation; survey records and project-specific report templates are not included. Running the workflow requires suitable inputs and configuration. The repository's [usage guide](https://github.com/qixue92/survey-analytics-reporting-pipeline/blob/main/USAGE.md) explains the execution order and requirements.

[View Source Code on GitHub](https://github.com/qixue92/survey-analytics-reporting-pipeline)
