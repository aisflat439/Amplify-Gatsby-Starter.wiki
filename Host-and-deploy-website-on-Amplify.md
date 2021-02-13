## Deployment

Step one for deploying this site is connecting the github repo to AWS. I used [this article](https://www.gatsbyjs.com/docs/how-to/previews-deploys-hosting/deploying-to-aws-amplify/) and the instructions were okay. In my case I had to select "Frontend Enviroments" in the Amazon Amplify dashboard. It was straightforward to authorize. It wasn't really obvious how to make a service role. The initial deploy took a while. If you just started a project, I suspect the best path is triple check that you ran `amplify push`. If you end up in spicy spot you need a role from [here](https://console.aws.amazon.com/iam/home?region=us-east-1#/roles).

## Gotchas

I am pretty sure that you can end up in weird spots with the `src/aws-exports.js` file and roles. You should get the "create role" dropdown. If you don't, I think that's a signal that you're in a spicy situation.