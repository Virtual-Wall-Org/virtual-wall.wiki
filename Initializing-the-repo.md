When initialising the virtual-wall repo for the first time I had to :
* Checkout the github project
* Run `cdk init --language typescript`
* Run `npm install @aws-cdk/aws-codedeploy @aws-cdk/aws-lambda @aws-cdk/aws-codebuild @aws-cdk/aws-codepipeline-actions @aws-cdk/aws-s3`

If you want to initialize the repo on your computer :
* Checkout the github project
* Run `npm install`

Once initilized you can use :
* `npm run build`to generate the compiled JS
* `npm run cdk synth` to see the CloudFormation template for the stacks
* `npm run cdk diff` to see difference between the existing Stack in cloud formation and your local definition
* `npm run cdk deploy` to update/create the stack in CloudFormation
* `npm run cdk destroy` to destroy the stack in CloudFormation

Don't forget that the CI/CD Stack needs a GitHub token (see [Using GitHub as Code Source](https://github.com/Virtual-Wall-Org/virtual-wall/wiki/CDK---Using-a-GitHub-repo-as-Code-Source) )

You might also want to check [how to deploy your dev stack](https://github.com/Virtual-Wall-Org/virtual-wall/wiki/Deploy-Dev-Stack).
