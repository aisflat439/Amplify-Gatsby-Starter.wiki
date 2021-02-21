## Amplify Add API

This command will walk you through through creating a GraphQl API. I still haven't quite gotten used to the selections. Choose GraphQl and when it asks if you have a schema yet, say no. Be sure to choose API key (I named mine APIKEY and gave it 365 days until it expires). Then update your type to something that makes sense. After that you can start building up types. But run `amplify push` as soon as you can that way it's up and you can move forward as needed. We'll also select Yes for code generation. 

## Wire up GraphQL and Gatsby

This starter comes with `gatsby-source-graphql` so we're good there. We do need to wire it up though. That looks basically like this:
```js
    {
      resolve: `gatsby-source-graphql`,
      options: {
        typeName: "YourTypeName",
        fieldName: "yourField",
        url: "aws-exports.js, the aws_appsync_graphqlEndpoint value",
        headers: {
          'x-api-key': "aws-exports.js, the aws_appsync_apiKey value"
        }
      }
    },
```
This wires everything up so you can query from Gatsby. For anything that you want access to statically, this is where you want to go.

## Create a Schema

In my case I wanted to make a Workout Schema. I knew for sure that I was looking for a Workout, with a description, name, and event. So my Schema looked like this.

```graphql
type Workout @model {
  id: ID!
  description: String!
  event: String!
  name: String!
}
```

## Add some data

For my API I needed to add some data, this helps get going with the buildling out the UI anyway. So I started with three pieces of data. I ran `amplify console api` and then chose `graphql`. This opens up the AWS GraphQL explorer and lets you make some data from your data model. You can do mutations here!

## Consume some data

You can consume the information in a relatively straightforward way. In my case I made a workout app so this would list the workouts
```js
const Workouts = () => {
  const { workout } = useStaticQuery(graphql`
    query {
      workout {
        listWorkouts {
          items {
            description
            name
            id
          }
        }
      }
    }
  `)
```

For me, for prototyping, this is perfect, but I need to recall that this is leveraging DynamoDB, so since a query like this would return all the workouts, I want to be sure to scope this tighter in the future.

## Expanding the Schema

My first concern with adding a relationship to my `Workout` type was that I'd have to edit `gatsby-config` in some way to indicate that this content is somehow conceptually different. It's not! If you define a relationship in Amplify, Gatsby will just pick it up. Let's try. First we'll update our schema with a `Score` type.

```graphql
type Score  @model 
  id: ID!
  score: String!
}
```

This sets us up for a score, that has an `ID!` and a score. We need to wire this value to the Workout the Amplify way. First we'll update the `Workout` to have a connection. This wires them up by id and sets a `keyname` so they can be linked together. The scores are added as an array of `[Score]` attributes. It's not required so no bang (`!`) operator.

```graphql
type Workout @model {
  ...
  scores: [Score] @connection(
    keyName: "workoutScores"
    fields: ["id"]
  )
}
```

Now we can update the score. First we add a key with the name `workoutScores`. that's the initial part of the connection. Up next, we tie a Score to a workout. A score can only have only have one `Workout` so when we wire that up it's `workout: Workout` rather than `scores: [Score]`. We declare the connection on the field `workout`. The next part is a little confusing for me so pay attention. The `@connection` field that we created on the `Workout` type we set to `id`. This is the workout ID. It's kinda like an argument we're passing to the `@connection`. Then, in the `@key` `fields` we're tying them togther. This is the field that the score will apply the `ID` from the workout to the `Score` type. You can see that actual connection as the `workoutId` attribute. Kinda convoluted but it makes sense. You have to be really explicit, tying together types. 

```graphql
type Score  @model 
            @key(
              name: "workoutScores",
              fields: ["workoutId", "score"]
            )
          {
  id: ID!
  workoutId: ID!
  score: String!
  workout: Workout @connection(fields: [ "workoutId" ])
}
```

## Visualizing our connections

Set up [https://github.com/aisflat439/Amplify-Gatsby-Starter/wiki/Admin-UI](Admin UI) and take a look if you want to visualize it. The only way I know how to get there from the CLI is by running `amplify console`, then it will ask you if you want to go to the Admin UI Dashboard. Nonetheless, a view of what our schema might look like visualized is this:

![Visualization of data held in amplify graphql backend](https://pbs.twimg.com/media/EuyIo2xVIAAl962?format=png&name=large)
