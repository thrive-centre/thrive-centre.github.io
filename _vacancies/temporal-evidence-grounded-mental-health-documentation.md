---
toc: true
toc_sticky: true
author_profile: true
date: 2026-12-07
title: "Temporal and Evidence-Grounded Large Language Models for Reliable Mental Health Clinical Documentation"
permalink: /vacancies/temporal-evidence-grounded-mental-health-documentation/
supervisory_team:
  - name: "Dr. Eman Alajrami"
    link: "https://www.uwl.ac.uk/staff/eman-alajrami"
project_description:
  intro: >
    Large Language Models (LLMs) have the potential to reduce the documentation burden on mental health professionals by transforming therapy session transcripts into structured clinical notes. However, hallucinations, temporal inconsistencies and omissions of clinically relevant information remain significant challenges to their reliability and clinical applicability. This research proposes a temporal and evidence-grounded LLM framework that explicitly represents clinical events and their chronological context, links generated clinical statements to source evidence and incorporates automated verification to improve documentation reliability.
  aim: "To develop and evaluate a reliable, explainable and generalisable LLM-based framework for automated mental health clinical documentation through temporal reasoning, evidence grounding and clinical verification."
  objectives:
    - "Investigate existing LLM-based clinical documentation approaches and establish a reproducible evaluation benchmark."
    - "Develop a novel temporal and evidence-grounded framework for clinical information extraction, structured documentation generation and verification."
    - "Evaluate the proposed framework against existing approaches, focusing on factual accuracy, temporal consistency, completeness and reliability."
    - "Investigate the generalisability and fairness of the proposed framework across different datasets."
    - "Develop an interactive research prototype and evaluate its clinical relevance, reliability and usability through independent mental health professional review."
  methodology:
    - "Literature Review and Data Preparation: Critical review, dataset investigation, annotation analysis and benchmark preparation."
    - "Baseline Development and Error Analysis: Reproduction of existing approaches and identification of common clinical documentation errors."
    - "Novel Framework Development: Integration of temporal clinical event representation, evidence-grounded generation and automated claim verification."
    - "Technical Evaluation: Comparative experiments, ablation studies, reliability assessment and statistical analysis."
    - "Generalisability and Fairness: Cross-dataset validation."
    - "Prototype Development and Clinical Validation: Development of an interactive documentation platform and independent evaluation by mental health professionals."
  expected_outcomes:
    - "Advance trustworthy AI in digital mental health."
    - "Support healthcare professionals with reliable AI-generated clinical documentation while maintaining clinical oversight and responsible use."
---

{% if page.supervisory_team and page.supervisory_team.size > 0 %}
## Supervisory Team
{% for s in page.supervisory_team %}
- **{% if s.link and s.link != blank %}[{{ s.name }}]({{ s.link }}){% else %}{{ s.name }}{% endif %}**
{% endfor %}
{% endif %}

{% if page.project_description %}
{% if page.project_description.intro and page.project_description.intro != blank %}
## Introduction
{{ page.project_description.intro }}
{% endif %}

{% if page.project_description.aim and page.project_description.aim != blank %}
## Research Aim
{{ page.project_description.aim }}
{% endif %}

{% if page.project_description.objectives and page.project_description.objectives.size > 0 %}
## Research Objectives
{% for objective in page.project_description.objectives %}
{{ forloop.index }}. {{ objective }}
{% endfor %}
{% endif %}

{% if page.project_description.methodology and page.project_description.methodology.size > 0 %}
## Research Methodology
{% for method in page.project_description.methodology %}
{{ forloop.index }}. {{ method }}
{% endfor %}
{% endif %}

{% if page.project_description.expected_outcomes and page.project_description.expected_outcomes.size > 0 %}
## Expected Research Contribution
{% for outcome in page.project_description.expected_outcomes %}
- {{ outcome }}
{% endfor %}
{% endif %}
{% endif %}
