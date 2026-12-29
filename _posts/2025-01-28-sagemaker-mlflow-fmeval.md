---
title: Track LLM model evaluation using Amazon SageMaker managed MLflow and FMEval
date: 2025-01-28
permalink: /posts/2025/01/sagemaker-mlflow-fmeval
excerpt_separator: <!--more-->
header:
 teaser: "posts/sagemaker-mlflow-fmeval/mlflow-architecture.jpg"
 og_image: "posts/sagemaker-mlflow-fmeval/mlflow-architecture.jpg"
tags:
  - sagemaker
  - mlflow
  - llm
  - fmeval
article_url: "https://aws.amazon.com/blogs/machine-learning/track-llm-model-evaluation-using-amazon-sagemaker-managed-mlflow-and-fmeval/"
code_url: "https://github.com/aws-samples/track-fmeval-evaluation-using-mlflow"
blurb: "LLM evaluation results tend to live in ad-hoc spreadsheets and notebook outputs. They deserve the same treatment as training metrics: logged, versioned, and comparable."
---
In this post, we show how to use FMEval and Amazon SageMaker to programmatically evaluate LLMs. FMEval is an open source LLM evaluation library, designed to provide data scientists and machine learning (ML) engineers with a code-first experience to evaluate LLMs for various aspects, including accuracy, toxicity, fairness, robustness, and efficiency.

<!--more-->

[Read the full post on the AWS Machine Learning Blog]({{ page.article_url }}){: .btn .btn--primary}
[Code on GitHub]({{ page.code_url }}){: .btn .btn--outline}
{: .post-links}

![Architecture of SageMaker managed MLflow: the MLflow tracking server's compute and metadata live in the SageMaker service account, while the artifacts are stored in an S3 bucket in the customer account](/images/posts/sagemaker-mlflow-fmeval/mlflow-architecture.jpg)

We demonstrate how to combine FMEval with Amazon SageMaker managed MLflow to track and compare LLM evaluation results, enabling systematic model selection and governance for your generative AI workflows.

**Why I wrote this.** LLM evaluation results tend to live in ad-hoc spreadsheets and notebook outputs, which makes model selection unreviewable. The point of this post is that evaluation metrics — accuracy, toxicity, fairness, robustness — deserve the same treatment as training metrics: logged, versioned, and comparable in an experiment tracker.
{: .notice--info}
