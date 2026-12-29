---
title: Accelerating ML experimentation with enhanced security AWS PrivateLink support for Amazon SageMaker with MLflow
date: 2024-12-09
permalink: /posts/2024/12/sagemaker-mlflow-privatelink
excerpt_separator: <!--more-->
header:
 teaser: "posts/sagemaker-mlflow-privatelink/architecture.png"
 og_image: "posts/sagemaker-mlflow-privatelink/architecture.png"
tags:
  - sagemaker
  - mlflow
  - privatelink
  - security
  - mlops
article_url: "https://aws.amazon.com/blogs/machine-learning/accelerating-ml-experimentation-with-enhanced-security-aws-privatelink-support-for-amazon-sagemaker-with-mlflow/"
code_url: "https://github.com/aws-samples/sagemaker-mlflow-private"
blurb: "My 2023 post solved authentication: who can talk to the tracking server. This one is about network isolation: which paths the data is allowed to travel at all."
---
Regulated environments don't get to choose between experiment tracking and network isolation — they need both. With AWS PrivateLink support for Amazon SageMaker with MLflow, data sent to MLflow Tracking Servers stays inside the AWS network, never touching the public internet. In this post, we go all the way: a SageMaker environment in a private VPC with *no* internet access, running full ML experimentation with MLflow.

<!--more-->

[Read the full post on the AWS Machine Learning Blog]({{ page.article_url }}){: .btn .btn--primary}
[Code on GitHub]({{ page.code_url }}){: .btn .btn--outline}
{: .post-links}

![Architecture: a SageMaker Studio domain in a private subnet of the customer VPC with no internet route; VPC endpoints for sagemaker.experiments, S3, sagemaker.api, codeartifact.api, EC2, ECR, CloudWatch Logs, and STS connect it over AWS PrivateLink to the managed MLflow tracking server in the SageMaker service account, the MLflow artifact bucket, and a private CodeArtifact PyPI repository](/images/posts/sagemaker-mlflow-privatelink/architecture.png)

Co-authored with Xiaoyu Xing and Tomer Shenhar, this post walks through a fully deployable AWS CDK stack: a SageMaker Studio domain in a private VPC without internet access, AWS CodeArtifact as a private PyPI repository so packages can still be installed, and VPC endpoints connecting SageMaker to S3, ECR, CloudWatch, and the managed MLflow tracking server — all over PrivateLink. We then run data preprocessing and XGBoost training with the SageMaker Python SDK's `@remote` decorator, with every job tracked in MLflow, and show how to lock the SageMaker execution role down with an `aws:SourceVpc` condition so MLflow is only reachable from inside the VPC.

**Why I wrote this.** My [2023 post on securing self-hosted MLflow](/posts/2023/05/secure-mlflow-aws) solved authentication — who can talk to the tracking server. This one is the other half of enterprise security: network isolation — which paths the data is allowed to travel at all. With PrivateLink support in managed MLflow, the no-internet-access setups that regulated customers actually run finally work without workarounds.
{: .notice--info}
