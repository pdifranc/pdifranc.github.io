---
title: "End-to-End ModelOps on SageMaker AI: Experiment to Production (AIM408)"
collection: talks
type: "Workshop"
permalink: /talks/2026-reinvent-aim408
venue: "AWS re:Invent 2026"
date: 2026-11-30
location: "Las Vegas, NV, USA"
tags:
  - mlops
  - sagemaker
  - mlflow
summary: "Taking one model from an experimental notebook to a governed, monitored production endpoint, co-presented twice with Nisha Gambhir."
highlight: "400-level workshop"
---

A lot of machine learning models never leave the notebook they were built in. In this 400-level workshop, co-presented with Nisha Gambhir and delivered twice (November 30 and December 2), participants took one model from an experimental notebook to a governed, monitored production endpoint on Amazon SageMaker AI. The labs covered experiment tracking with SageMaker managed MLflow, scaling out with processing and training jobs, automated Model Card completion, a SageMaker pipeline with the Model Registry, a real-time endpoint with data drift and model quality monitoring, and a SageMaker Project that deploys an approved model to staging and gates production behind manual approval. Governance ran through every lab: each registered model version had to carry an explainability and fairness report and a completed Model Card, and pass an approval gate enforced by IAM, before anything could deploy it. The notebooks are on [GitHub](https://github.com/aws-samples/amazon-sagemaker-from-idea-to-production/tree/dev), and the workshop builds on [MLOps: from idea to production in six steps](https://catalog.workshops.aws/mlops-from-idea-to-production).
