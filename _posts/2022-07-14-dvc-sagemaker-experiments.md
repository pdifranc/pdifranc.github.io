---
title: Track your ML experiments end to end with Data Version Control and Amazon SageMaker Experiments
date: 2022-07-14
permalink: /posts/2022/07/dvc-sagemaker-experiments
excerpt_separator: <!--more-->
header:
 teaser: "posts/dvc-sagemaker-experiments/architecture.png"
 og_image: "posts/dvc-sagemaker-experiments/architecture.png"
tags:
  - sagemaker
  - mlops
  - dvc
  - experiments
article_url: "https://aws.amazon.com/blogs/machine-learning/track-your-ml-experiments-end-to-end-with-data-version-control-and-amazon-sagemaker-experiments/"
code_url: "https://github.com/aws-samples/amazon-sagemaker-experiments-dvc-demo"
blurb: "SageMaker Experiments has since been superseded by managed MLflow, but the core idea still applies: version data and code together with experiment metrics."
---
Data scientists often work towards understanding the effects of various data preprocessing and feature engineering strategies in combination with different model architectures and hyperparameters. Doing so requires you to cover large parameter spaces iteratively, and it can be overwhelming to keep track of previously run configurations and results while keeping experiments reproducible.

<!--more-->

[Read the full post on the AWS Machine Learning Blog]({{ page.article_url }}){: .btn .btn--primary}
[Code on GitHub]({{ page.code_url }}){: .btn .btn--outline}
{: .post-links}

![Architecture: a SageMaker Studio notebook configures Git and DVC in AWS CodeCommit, launches a SageMaker Processing job that stores the versioned dataset in Amazon S3 and syncs its metadata with Git, then launches a SageMaker Training job that pulls the data from S3 and records the Git commit in SageMaker Experiments](/images/posts/dvc-sagemaker-experiments/architecture.png)

This post walks through how to use Data Version Control (DVC) alongside Amazon SageMaker Experiments to track data and code changes together with ML experiment metrics, providing end-to-end traceability for your ML workflows.

**2026 update.** SageMaker Experiments has since been superseded by [managed MLflow on Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/mlflow.html) as the experiment-tracking layer. The core idea — versioning data and code together with experiment metrics — still applies unchanged; for the current take on it, see the successor post: [End-to-end lineage with DVC and SageMaker AI MLflow apps](/posts/2026/04/dvc-sagemaker-mlflow-lineage).
{: .notice--info}
