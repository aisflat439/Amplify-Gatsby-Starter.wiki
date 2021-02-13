## Deployment

Step one for deploying this site is connecting the github repo to AWS. I used [this article](https://www.gatsbyjs.com/docs/how-to/previews-deploys-hosting/deploying-to-aws-amplify/) and the instructions were okay. In my case I had to select "Frontend Enviroments" in the Amazon Amplify dashboard. It was straightforward to authorize. It wasn't really obvious how to make a service role. The initial deploy took a while. 

## Gotchas

I am pretty sure that you can end up in weird spots with the `src/aws-exports.js` file