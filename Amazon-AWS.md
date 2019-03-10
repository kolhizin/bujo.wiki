## Used manuals:
* https://docs.aws.amazon.com/en_us/rekognition/latest/dg/text-detecting-text-procedure.html
* https://docs.aws.amazon.com/en_us/rekognition/latest/dg/images-bytes.html
* https://docs.aws.amazon.com/en_us/rekognition/latest/dg/getting-started.html
* https://us-east-2.console.aws.amazon.com/rekognition/home?region=us-east-2#/text-detection

## Action log:
1. Create AWS Account (personal account / cc)
2. Created new user (Administrator) in console.aws.amazon.com with AWS Management Console access using manual https://docs.aws.amazon.com/en_us/IAM/latest/UserGuide/getting-started_create-admin-group.html
3. Created new user (rekognition_test) with programmatic access & permissions: *AmazonRekognitionFullAccess*, *AmazonS3ReadOnlyAccess*.
4. Installed AWS CLI: `pip install awscli --upgrade`

Note: `aws --version` fails due to .py files not associated with application
Solution (https://github.com/aws/aws-cli/issues/3518): run in `cmd` with admin priviliges:
```
assoc .py=pyautofile
ftype pyautofile="C:\Anaconda3\python.exe" "%1" %*
```
5. Installed boto3: `pip install boto3`
6. Configured aws using: `aws configure` and set up keys from *step 3*. It creates 2 files in Users\<UserName>\.aws\.
7. Ran sample code from https://docs.aws.amazon.com/en_us/rekognition/latest/dg/images-bytes.html

**Works only with english**
<span style="color:blue">some *blue* text</span>.