# Deploying Lambda functions for monitoring AWS service usage with Anodot

## Supported services
* EC2
* EBS
* S3
* ELB
* NateGateway

## Installation and package build

Preliminary notes:
* Building and installation of the Lambda file is performed with the Make tool via Docker; make sure you have a Docker Engine available.
* To create the necessary infrastructure, we will use Terraform (https://www.terraform.io/docs/index.html).
* All necessary tasks are described in the Makefile below.
* To upload the Lambda function to AWS you need to create a zip archive with the binary file you will build.

Run "make help" to see all available tasks:

```
make help
 Available tasks:
	 build-image     -- build image usage_lambda:1.0 with all necessary dependencies for lambda function build and lamdba function creation
	 build           -- will build source code. Lambda function binary name usage_lambda
	 create-archive  -- will create archive with binary ready to upload on S3
	 clean           -- will delete archive and binary
	 make copy_to_s3 LAMBDA_S3=your-bucket-name           -- copy lambda archive to s3
	 make copy_config_s3 LAMBDA_S3=your-bucket-name       -- copy config file to s3
	 clean-image     -- will delete usage_lambda image
	 deploy          -- will run build-image, build, build-image, copy_to_s3

 Terraform related tasks:
	 terraform-init     -- will initialize terraform providers and modules
	 terraform-plan     -- will create an execution plan. Shows what will done. What services will be created
	 terraform-apply    -- will apply an execution plan.
	 terraform-plan-destroy    -- will create a plan of destroying lambda function.
	 terraform-apply-destroy   -- will destroy lambda functions.
	 create-function           -- will run  terraform-init, terraform-plan, terraform-apply .
```

## Installation steps

Prior to installing, ensure you have the Make tool installed on your machine and set the following environment vars:
```
AWS_DEFAULT_REGION = <Your Region>
AWS_SECRET_ACCESS_KEY = <Your Secret AWS Access Key>
AWS_ACCESS_KEY_ID = <Your AWS Access Key ID>
```

The following steps describe how to create and deploy the Lambda function:
1. Build and upload the Lambda binary:
```
make deploy LAMBDA_S3=your-bucket-name
```
2. Fill terraform/input.tfvars with your data. This is the file needed by Terraform to store Terraform vars.
```
cat input.tfvars
# Token of anodot customer
token     =
# Url to anodot
anodotUrl =
# s3 bucket where lambda function stored
s3_bucket =

# Regions where metrics will be fetched:
regions = ["region1", "region2"]
```

Note that for each region a separate function will be created (it will fetch metrics for this region), but it will be deployed into AWS_DEFAULT_REGION.

3. Update cloudwatch_metrics.yaml with the regions and metrics you need to push.
4. Deploy the Lambda function into AWS.
```
make create-function
```

Note that Terraform will create a state file in the terraform/ directory. The state is highly important for future updates and managing infrastructure.

## FAQ
### How do I specify the different regions to receive Cloudfront metrics?
```
ap-south-1:
  Cloudfront:
    Region: us-east-1 # Add this options in you need metrics from different region
    CloudWatchMetrics:
    - Name: BytesDownloaded
      Id: test1
      Namespace: AWS/CloudFront
      Period: 3600
      Unit: None
      Stat:  Average
```
In the example above, Cloudfront metrics will be fetched and pushed for us-east-1 and EBS and EC2 for ap-south-1.

### How do I destroy Lambda functions?
```
make terraform-plan-destroy -- to create plan 

make terraform-apply-destroy -- to apply destroy
```

### If I want to deploy a function in multiple accounts, how can I distinguish between the metrics?
Add the variable accountId into the input.tfvars file and the property account_id is added to your metrics.

### What are custom metrics?
A custom metric is a metric calculated directly by the Lambda function (not fetched from Cloudwatch).
For example, EBS has the custom metric: Size. 
Similarly, EC2 has the custom metric of CoreCount and VCpuCount - core count with hyperthreading.

### How do I configure which metrics are pushed per region?
Each region should have a separate section in the cloudwatch_metrics.yaml file with the list of metrics to be fetched, as in the example below:
```
us-east-1: # Region where lambda supposed to fetch metrics
  Cloudfront:
    CloudWatchMetrics:
    - Name: BytesDownloaded
      Id: test1
      Namespace: AWS/CloudFront
      Period: 3600
      Unit: None
      Stat:  Average
ap-south-1:
  EBS:
    CustomMetrics:
      - Size
  EC2:
    CustomMetrics:
      - CoreCount
```
