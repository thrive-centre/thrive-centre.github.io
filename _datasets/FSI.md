---
layout: default
title: UNITY-FSI
permalink: /datasets/FSI
---

<link rel="stylesheet" href="{{ '/assets/css/datasets.css' | relative_url }}">

<div class="page-wrap" markdown="1">



# UNITY-FSI Dataset

{: .text-center}
[Download Datasets](#req-data){: .btn .btn--primary .btn--large}

The UNITY-FSI dataset is a collection of anonymised apical echocardiography images and videos assembled to support research into apical foreshortening. It brings together expert-annotated left ventricular (LV) and left atrial (LA) segmentation frames, longitudinal recordings in apical four-chamber (A4C) and apical two-chamber (A2C) views, and independent expert-ranking cohorts.

The data were sourced from the Imperial College Healthcare NHS Trust echocardiography database. Examinations were acquired in routine clinical care by experienced sonographers using ultrasound systems from multiple vendors. A convolutional neural network (CNN) view classifier was used to identify the required apical views. The imaging data were exported in fully anonymised form under Health Research Authority approval. The four dataset components were separated at the patient level, so no patient contributed data to more than one component.

## Dataset Components

### 1. Segmentation Development Dataset

This component contains **931 A4C and A2C frames** annotated by experts on the UNITY platform with LV and LA segmentation masks. It was assembled for segmentation model development and encoder comparison. The dataset was split at the patient level into training, tuning, and internal validation subsets, using an approximate 80/10/10 allocation. The reliability of measurements derived from the masks was assessed against the UnityLV-MultiX multi-expert consensus.

### 2. Longitudinal Within-Patient Cohort

This cohort contains **1,499 apical videos from 100 patients**: **861 A4C** and **638 A2C** videos. Each patient contributed **4–6 studies within one year**. Cases were selected to exclude major clinical changes expected to alter LV geometry.

The repeated studies provide within-patient data for constructing a relative LV-length reference and developing the view-specific Foreshortening Severity Index (FSI). The cohort was also used in analyses involving independently measured ejection fraction (EF) and global longitudinal strain (GLS).

### 3. Between-Patient Expert-Ranking Cohort

This cohort contains **412 A4C scans from different patients**. **Twenty-nine experts** completed **1,852 ranking tasks** between July 2024 and March 2026, producing **11,135 scan judgements**. Of the tasks, **1,842 consisted of six scans**. The resulting rankings and consensus annotations provide expert assessments across patients.

### 4. Within-Patient Expert-Ranking Cohort

This cohort contains **220 videos from 17 patients**, with **10–18 videos per patient**. All videos for each patient were acquired during the same examination and cover a range of apical foreshortening. **Eleven experts** ranked the videos. This cohort was kept separate from model training, cue normalisation, principal component analysis (PCA) derivation, and tuning.

## Data and Annotations

The dataset includes expert LV and LA segmentation masks for the segmentation development frames, longitudinal apical videos, and expert rankings for the between-patient and within-patient cohorts. The videos and frames support analyses of anatomical motion, geometry, and shape in A4C and A2C views. Dataset components have distinct roles in segmentation development, within-patient FSI development, and expert assessment; the patient-level separation prevents a patient from appearing in more than one component.

## Review Access

This page describes the UNITY-FSI dataset for manuscript review. The dataset is being provided for reviewer access only and is not being announced as a public release. The associated work is currently under review.

---

## Request Access to the Project Dataset {#req-data}

**If you wish to request access, please complete the form below:**

<form action="https://formspree.io/f/mpwlgleg" method="POST">
  <input type="text" name="name" placeholder="Your Name" required><br><br>
  <input type="email" name="email" placeholder="Your Email" required><br><br>
  <input type="text" name="institution" placeholder="Institution/Workplace" required><br><br>
  <input type="text" name="dataset" value="UNITY-FSI" readonly>
  <textarea name="message" rows="5" placeholder="Please let us know why you would like access to this dataset and what you intend to use it for" required></textarea><br><br>
  <button type="submit" class="btn btn--primary btn--large">Submit</button>
</form>

</div>

