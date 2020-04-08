To use GitHub as source for our CI/CD Pipeline in CDK we had to do some configurations.

## Getting a token
First we needed a token to allow AWS CodePipeline to access our GitHub account.
* We created the token following the [AWS Guidelines](https://docs.aws.amazon.com/codepipeline/latest/userguide/GitHub-authentication.html)
* We stored the token in AWS Secret Manager using the command `aws secretsmanager create-secret --name 'virtual-wall-secrets/github/token' --secret-string '{"github-token":"<OUR GITHUB TOKEN HERE>"}'`


## Configuring our stack

In the [virtual-wall-cicd-stack](https://github.com/Virtual-Wall-Org/virtual-wall/blob/master/lib/virtual-wall-cicd-stack.ts) file :

We retrieved the token with a lookup to the AWS secret manager :
```typescript
const oauthToken = cdk.SecretValue.secretsManager('virtual-wall-secrets/github/token', { jsonField: 'github-token' });
```    

And we declared our Source Action as :
```typescript
new codepipeline_actions.GitHubSourceAction({
          actionName: 'GitHub_Source',
          owner: "Virtual-Wall-Org",
          repo: "virtual-wall",
          branch: 'master',
          oauthToken: oauthToken,
          output: sourceOutput
});
```


## Documentations
* https://medium.com/hatchsoftware/using-the-aws-cdk-to-build-scheduled-lambda-functions-13eb1674586e
* https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line
* https://docs.aws.amazon.com/codepipeline/latest/userguide/GitHub-authentication.html