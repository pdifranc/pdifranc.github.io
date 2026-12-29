---
title: End-to-end lineage with DVC and Amazon SageMaker AI MLflow apps
date: 2026-04-21
permalink: /posts/2026/04/dvc-sagemaker-mlflow-lineage
excerpt_separator: <!--more-->
header:
 teaser: "posts/dvc-sagemaker-mlflow-lineage/architecture.png"
 og_image: "posts/dvc-sagemaker-mlflow-lineage/architecture.png"
tags:
  - sagemaker
  - mlflow
  - dvc
  - mlops
  - lineage
article_url: "https://aws.amazon.com/blogs/machine-learning/end-to-end-lineage-with-dvc-and-amazon-sagemaker-ai-mlflow-apps/"
code_url: "https://github.com/aws-samples/sample-amazon-sagemaker-mlflow-dvc-lineage"
blurb: "Most MLOps failures aren't modeling problems. They're lineage, versioning, and access-control problems."
---
Production ML teams often struggle to trace the full lineage of a model back to the exact data and code that trained it. In this post, we close that gap by combining DVC for data versioning, Amazon SageMaker AI for scalable processing and training, and Amazon SageMaker AI MLflow Apps for experiment tracking and model registry — turning multi-day audit investigations into a single query.

<!--more-->

[Read the full post on the AWS Machine Learning Blog]({{ page.article_url }}){: .btn .btn--primary}
[Code on GitHub]({{ page.code_url }}){: .btn .btn--outline}
{: .post-links}

## Webinar

I joined the DVC team for a webinar on the record-level lineage pattern from this post, including how DVC, Amazon SageMaker AI, and MLflow work together to trace a model back to the individual records used to train it.

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/jGCdTopg95c" title="Record-Level ML Lineage with Amazon SageMaker AI, MLflow and DVC" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

![Architecture: DVC versions datasets in Amazon S3 while SageMaker AI runs processing and training jobs; every MLflow run logs the DVC Git commit hash, tying the model in the MLflow registry back to the exact data version that produced it](/images/posts/dvc-sagemaker-mlflow-lineage/architecture.png)

We walk through two deployable patterns you can run end-to-end in your own AWS account: a foundational **dataset-level lineage** pattern, where every MLflow run logs the DVC commit hash (`data_git_commit_id`) that points to the exact versioned dataset in Amazon S3; and a **record-level lineage** pattern for regulated environments (healthcare, financial services, GDPR opt-out scenarios) that adds manifests and a consent registry so you can answer questions like *"which models were trained on patient X's data?"* instantly from MLflow artifacts. The result is a clean separation of concerns — DVC owns data-to-training lineage, MLflow owns training-to-deployment lineage, and the Git commit hash ties them together.

**Why I wrote this.** A conviction from years of customer work: most MLOps failures aren't modeling problems — they're lineage, versioning, and access-control problems. This post is the successor to my [2022 DVC + SageMaker Experiments post](/posts/2022/07/dvc-sagemaker-experiments), rebuilt on managed MLflow and extended to the record-level lineage questions that auditors actually ask.
{: .notice--info}
