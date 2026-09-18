# Next-Day Flow Mapping with Multi-Source Inputs

[简体中文](README.zh-CN.md) · Machine Learning course group project

## Project at a glance

The course project explores next-day flow-intensity prediction on a two-dimensional catchment grid. Its report and presentation describe combining time-varying precipitation, temperature, and soil-moisture inputs with static terrain and land-cover variables, then using a fully convolutional model with supervision at gauge locations. The reported experiments compare configurations with and without previous-flow input.

## My contribution and evidence

Zhengyang Wang is named among the four group members on the [final presentation](slides/group-final-presentation.pptx) ([reading PDF](slides/group-final-presentation.pdf)) and as a coauthor of the [course report](reports/course-report.pdf). The available artifacts do not assign individual implementation modules, so this portfolio describes my participation as group work. It does not attribute the full model or data pipeline to one person.

## How to review

Start with the presentation's data overview, model design, and experiments, then consult the report for methods and limitations. The published PPTX has selected embedded images recompressed to reduce size; the original local deck remains unchanged, and all 27 slide XML files are identical. The report's numerical comparisons are **course-reported results**. The repository does not contain a matched training dataset, environment, run configuration, or model checkpoint sufficient to replay them.

## Scope and limits

This repository documents the 2025 Machine Learning **course project**. Later hydrological research is a separate line of work; its data splits, models, and results must not be treated as this course project's experiments. The root-level `CNN-RNN.ipynb` covers other classroom exercises, including Chinese character OCR, and is not flood-model source code. Root-level exam and review files are historical uploads, not project deliverables. Dense grid outputs described in the report do not by themselves demonstrate validated ungauged forecasting or hydrological routing.
