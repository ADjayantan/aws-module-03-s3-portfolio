# Jayantan AD | Amazon S3 portfolio

[Open the live portfolio](https://adjayantan.github.io/aws-module-03-s3-portfolio/)

Module 03 of the AWS Cloud & DevOps internship at Codomax Digital Solutions.

The public preview runs on GitHub Pages. AWS account activation is pending, so the bucket, upload and S3 endpoint have not yet been verified. The portfolio is one HTML file with inline CSS and an original SVG illustration. Open `index.html` directly to preview it.

## How S3 serves the page

A bucket holds objects. Here the object key is `index.html`. When a visitor requests the website root, S3 serves the configured index document. S3 Standard suits a frequently viewed page. Standard-IA is for less frequent reads and adds retrieval charges. Glacier Deep Archive suits long-term copies that can wait for restoration.

## Publish on AWS after activation

Use a new, dedicated bucket for public content only. The included CloudFormation template grants anonymous readers access to the single index object. It keeps ACLs disabled and grants no public listing, uploads or deletion. Account or organization restrictions can override this policy. Leave those protections in place and use a private S3 origin with CloudFront OAC if needed.

With an authenticated AWS CLI, run from this directory in PowerShell. Storage and requests may incur charges.

```powershell
aws cloudformation deploy --stack-name jayantan-portfolio-03 --template-file website.yaml --region ap-south-1
$bucket = aws cloudformation describe-stacks --stack-name jayantan-portfolio-03 --region ap-south-1 --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text
aws s3 cp index.html "s3://$bucket/index.html" --region ap-south-1 --content-type text/html --cache-control no-cache
aws s3api head-object --bucket $bucket --key index.html --region ap-south-1
aws cloudformation describe-stacks --stack-name jayantan-portfolio-03 --region ap-south-1 --query "Stacks[0].Outputs[?OutputKey=='Website'].OutputValue" --output text
```

Open the printed website URL in a private window. Direct S3 website endpoints serve HTTP. Use CloudFront for HTTPS. To update the page, edit the HTML and repeat the copy command with the same key. For cleanup, remove only the demo index object, then delete the demo stack.

[AWS website tutorial](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html) | [Storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) | [Access settings](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
