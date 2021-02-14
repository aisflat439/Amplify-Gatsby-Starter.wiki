## Deployment

Step one for deploying this site is connecting the github repo to AWS. I used [this article](https://www.gatsbyjs.com/docs/how-to/previews-deploys-hosting/deploying-to-aws-amplify/) and the instructions were okay. In my case I had to select "Frontend Enviroments" in the Amazon Amplify dashboard. It was straightforward to authorize. It wasn't really obvious how to make a service role. The initial deploy took a while. If you just started a project, I suspect the best path is triple check that you ran `amplify push`. If you end up in spicy spot you need a role from [here](https://console.aws.amazon.com/iam/home?region=us-east-1#/roles).

## Gotchas

I am pretty sure that you can end up in weird spots with the `src/aws-exports.js` file and roles. You should get the "create role" dropdown. If you don't, I think that's a signal that you're in a spicy situation. What worked for me was ensuring that I initialized amplify, added auth, and pushed to amplify. Then, second, I can configure deployment

## Add a domain (Google Domains)

I had a a little dropdown that said "Learn how to get the most out of Amplify Console". I navigated to Domain Management from there, but it's the same menu as the one on the left that says `Domain management`. I pasted in the domain I had purchased from Google Domains and hit save. This triggered a domain verification step. Since I had purchased the domain from Google Domains I followed the article [found here](https://docs.aws.amazon.com/amplify/latest/userguide/to-add-a-custom-domain-managed-by-google-domains.html) and added the CNAME as directed.