---
title: "Vertebral Deformity Prediction"
toc: false
header:
  overlay_color: "#000"
  overlay_filter: "0.6"
  overlay_image: /assets/images/projects/spinal.jpg
  caption: ""
excerpt: "AI-driven prediction of progressive vertebral deformity following osteoporotic spine fractures using radiographic and clinical data."
intro: 
  - excerpt: >
      This project aims to develop predictive models to identify patients at high risk of progressive deformity after acute vertebral fractures, a major cause of morbidity in older adults.
  - excerpt: >
      By integrating imaging biomarkers and clinical data, we seek to support personalised risk stratification and timely intervention using interpretable, clinically aligned AI.
---

## Project Overview

Osteoporotic vertebral fractures are a leading cause of disability and spinal deformity in ageing populations. While some fractures heal without progression, others lead to severe kyphosis and chronic pain. Current tools like FRAX do not account for vertebra-specific features or deformity progression. This project addresses the clinical gap by developing AI models that predict progression based on radiographic and demographic information.

## Objectives

- Identify which imaging and clinical features are linked to progressive vertebral deformity.
- Build AI models that combine spine imaging with clinical information, such as age, previous fractures and bone health.
- Test how well the models perform across different hospitals and patient populations.
- Provide interpretable outputs that clinicians can understand and question.

## Methodology

- **Study design**: A multi-site study using existing NHS imaging and clinical records. It involves no change to patients' care.
- **Data**: Spine X-rays, with CT and MRI where available, from the time of the fracture and from follow-up, together with relevant clinical information. Patient identifiers are removed before data are used for research.
- **Early development**: Public spine imaging datasets have been used to test the image processing, annotation and modelling methods.
- **Annotation**: Fracture severity, vertebral height loss, shape measurements and alignment angles will be labelled with input from radiologists.
- **Model development**: Deep learning models for imaging will be combined with models that use clinical data. Visual explanations will show which parts of an image influence a prediction.
- **Validation**: Predictions will be compared with patient outcomes and existing fracture risk calculators. Performance will also be checked across age, sex and ethnic groups.

## Potential Impact

If validated, this research could help to:

- Identify patients at higher risk of deformity earlier
- Inform decisions on monitoring, bracing or early intervention
- Reduce long-term disability and pressure on health services

## Clinical Partners

- **Lead NHS site**: [University Hospital Southampton NHS Foundation Trust](https://www.uhs.nhs.uk/), where the local principal investigator is Mr Kyriakos Giannoulis, Consultant Spinal Surgeon
- **Planned further site**: Luton and Dunstable University Hospital, part of [Bedfordshire Hospitals NHS Foundation Trust](https://www.bedfordshirehospitals.nhs.uk/)

## Approvals and Sponsorship

- **Sponsor**: University of West London
- **University ethics approval**: January 2025
- **Health Research Authority (HRA) and Health and Care Research Wales (HCRW) approval**: December 2025 (IRAS project ID 344377)

## Project Team

- **PhD Student**: [Lasun Sosanya](/people/lasun-sosanya/)  
- **Supervisors**: [Dr Jin Luo](https://www.uwl.ac.uk/staff/jin-luo), [Prof Massoud Zolgharni](https://www.uwl.ac.uk/staff/massoud-zolgharni)  

## Related Project

- [Predicting MRI Need in Spinal Fractures](/projects/spinal-mri/)

*This is a research project. It does not provide diagnostic interpretation or automated clinical decision-making. Any use in clinical care requires appropriate evaluation and validation.*
