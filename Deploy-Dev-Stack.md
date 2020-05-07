In order to test your changes you can deploy a stack with the code from your working station.

To do so you just have to run 
> npm run build  
> npm run cdk deploy LocalVirtualWallStack

This will create the full stack and use :
- the content of your _static_ folder to fill the website s3 bucket
- the content of your _lambda_ folder as code for the lambda functions


 