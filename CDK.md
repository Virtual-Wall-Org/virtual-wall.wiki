To create our AWS infrastructure we will use CDK : [https://docs.aws.amazon.com/cdk/latest/guide/home.html](https://docs.aws.amazon.com/cdk/latest/guide/home.html)

# Developpement Guide
- First we need to install NPM on our dev machine if not already done.
NPM can be found at [https://nodejs.org/en/](https://nodejs.org/en/)
- We need aws cli to interact with AWS.
AWS cli can be found at [https://aws.amazon.com/fr/cli/](https://aws.amazon.com/fr/cli/)

Once NPM is installed, retrieve dependancy with :
`npm install`

And we can check CDK is properly installed with 
`npm run cdk version`

To get a good understanding of CDK you should do the examples in the CDK Guide [https://docs.aws.amazon.com/cdk/latest/guide/examples.html](https://docs.aws.amazon.com/cdk/latest/guide/examples.html).

In our case, we will start with a single repo that will have several stacks :
* The first stack will provision all the CI/CD resources we will need to build the app
* We will add stacks for the various parts of the application as needed (front, back, ...). Those stacks will be used by our CI/CD to provision the environments.

To see an example of that you can look at the CDK example [Code Pipeline](https://docs.aws.amazon.com/cdk/latest/guide/codepipeline_example.html).



