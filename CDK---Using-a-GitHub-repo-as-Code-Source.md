To use GitHub as source for our CI/CD Pipeline in CDK we had to do some configurations.

In the virtual-wall-cicd-stack.ts file we declared our Source Action as :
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

The OAuth token is defined as a lookup to the AWS secret manager :
```typescript
const oauthToken = cdk.SecretValue.secretsManager('virtual-wall-secrets/github/token', { jsonField: 'github-token' });
```    

Documentations :
* https://medium.com/hatchsoftware/using-the-aws-cdk-to-build-scheduled-lambda-functions-13eb1674586e
* https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line
* https://docs.aws.amazon.com/codepipeline/latest/userguide/GitHub-authentication.html