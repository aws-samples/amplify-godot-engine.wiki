In today's gaming landscape, the inclusion of robust multiplayer features has become a key factor in driving a title's commercial success and longevity. One of the core elements that enhances the multiplayer experience is the implementation of a leaderboard system, allowing players to track their progress, compare their skills against others, and strive for top rankings.

In this lab, you will walk through the process of creating a leaderboard for a a single player game. You will cover the essential components, design considerations, and the technical implementation using the Godot Engine and AWS Amplify. By the end of this lab, you will have a solid understanding of the steps involved in building a scalable and engaging leaderboard feature that can elevate your multiplayer game experience.

## 1. Create the GitHub repository

First, you'll leverage the [AWS Amplify Godot Engine Template](https://github.com/aws-samples/amplify-godot-engine-template), which includes a game already configured with a web export. This allows us to quickly set up our development environment and get a working version of the game deployed, saving us valuable time and resources.

[![Create Button]][Create Link]

Use the form in GitHub to finalize your repo's creation.

[Create the GitHub repository](Create-the-GitHub-repository.jpg)

[![Create the GitHub repository](Create-the-GitHub-repository.jpg)](Create-the-GitHub-repository.mp4)

**_Developer Experience_**: Provides a pre-configured template to quickly set up a Godot Engine game with a web export, streamlining the development process.

**_Business Value_**: Reduces development time and resources, allowing you to focus on building your game features.

## 2. Deploy with AWS Amplify

By linking our new repository to an AWS Amplify project, we can seamlessly manage the backend infrastructure and streamline the deployment process, ensuring a consistent and reliable game experience for our players.

Now that the repository has been created, deploy it with Amplify.

[![Deploy Button]][Deploy Link]

Select GitHub. After you give Amplify access to your GitHub account via the popup window, pick the repository and main branch to deploy. Make no other changes and click through the flow to Save and deploy.

[VIDEO 2](
    1. Create an AWS Account ()
    2. Connect AWS Amplify to your Github account
    3. Deploy the create repo in your AWS environment
)

AWS Amplify does not support building Godot Engine application by default. Nevertheless, AWS Ampify is offering the option to use a custom build image for your application.  [AWS Amplify Godot Engine Custom Build Image](https://github.com/aws-samples/amplify-godot-engine-custom-build-image) is a project made to build and deploy custom build image for the Godot Engine. You can find all available AWS Amplify Godot Engine images in the [AWS Elastic Container Registry (ECR) Public Gallery](https://gallery.ecr.aws/f7u9w0t1/amplify-godot-engine/).

**_Developer Experience_**: Offers a seamless deployment process by connecting the repository to an AWS Amplify project, managing the backend infrastructure.

**_Business Value_**: Ensures a consistent and reliable game experience for players, freeing up development resources to focus on game features.

## 3. Authenticate your players (Auth)

Implementing authentication is a crucial step in enhancing user engagement and security. By integrating authentication features into our game, we can unlock personalized experiences, such as leaderboards, achievements, and even in-game purchases tied to individual player accounts. This not only improves the overall player experience but also enables us to gather valuable user data and insights, which can inform our future content and feature development.

[VIDEO 3.1](
    1. Create a user in AWS Amplify Backoffice
    2. Enable authentication in the backend client code
)

With the Amplify app now configured for authentication, you can use the provided [AWS Amplify Godot Engine Plugin](https://github.com/aws-samples/amplify-godot-engine-plugin) and leverage the built-in functions to handle authentication requests from my Godot game client.

First, I'll create a login form that will call those functions. Once both the Amplify app and the Godot client are configured to use authentication, I can commit the changes to the repository, which will trigger an automatic build of my game. Now, players will need to authenticate to access the game, and I'll be able to leverage their usernames for various purposes.

[VIDEO 3.2](
    1. Create a user in AWS Amplify Backoffice
    2. Enable authentication in the backend client code
    3. Create the authentication form in the game
)

AWS Amplify offers a wide range of authentication capabilities. You can find how to setup your specific requirements in the [AWS Amplify Documentation authentication section](https://docs.amplify.aws/react/build-a-backend/auth/) or dive even deeper into [Amazon Cognito](https://docs.aws.amazon.com/cognito/), AWS identity management which is used under the hood.

**_Developer Experience_**: Provides a comprehensive authentication solution, enabling personalized experiences and user data collection.

**_Business Value_**: Improves player engagement, security, and enables data-driven feature development.

## 4. Create the leaderboard (Data)

Integrating a leaderboard feature is a powerful way to drive player engagement and competition. By allowing users to track their progress, compare their skills against others, and strive for top rankings, we can encourage repeat play sessions and foster a thriving community around our game. The Amplify platform provides us with the necessary tools to set up the backend infrastructure and connect it to our game client, making the implementation process streamlined and efficient.

AWS Amplify offers persistence capabilities that do not require to know backed programming nor databases. It uses a simple schema to describe the data you want to store and persist on your backend. We will create a leaderboard object to store a player name and score.
This can be done very easily by updating the schema with 2 lines of code and absolutely no backend programming knowledge.

[VIDEO 4.1](
    1. Create the leaderboard data type
    2. Deploy the data type in the backend
    3. Explore the created resources in the AWS Console
)

Now we have created our leaderboard capability, we are going to update our client code to send players score to the backend after each session.

[VIDEO 4.2](
    1. Send score to the backend
)

Our players' scores are now stored in our backend. To finalize the feature and create a competitive environment, we need to display the leaderboard in the game.

[VIDEO 4.3](
    1. Create the leaderboard in the game
)

AWS Amplify offers advanced data persistence capabilities. You can find how to set up your specific requirements in the [AWS Amplify Documentation data section](https://docs.amplify.aws/react/build-a-backend/data/) or dive even deeper into [Amazon DynamoDB](https://docs.aws.amazon.com/dynamodb/) AWS key-value and document database service and [Amazon AppSync](https://docs.aws.amazon.com/appsync/) AWS GraphQL and Pub/Sub service, which are used for API and Persistence features under the hood.

**_Developer Experience_**: Provides a simple and efficient way to set up the backend infrastructure for a leaderboard feature, connecting it to the game client.

**_Business Value_**: Enhances player engagement and community building, driving repeat play sessions and game success.

## 5. Export the game for other platforms (Storage)

We know Web is not the preferred platform for indie games. The ability to build our game for multiple platforms is crucial for expanding our user base and maximizing revenue opportunities. By leveraging Amplify's platform-agnostic approach, we can easily configure our build process for different target platforms, such as mobile and desktop. This not only allows us to reach a wider audience but also ensures a consistent user experience across all devices, further strengthening our game's brand and player loyalty.

[VIDEO 5](
    1. Update the build scripts
    2. Deploy the new version
    3. Download a Mac, Windows or Linux version
    4. Play the game with the downloaded version
)

AWS Amplify offers advanced object storage capabilities. You can find how to set up your specific requirements in the [AWS Amplify Documentation storage section](https://docs.amplify.aws/react/build-a-backend/storage/) or dive even deeper into [Amazon S3](https://docs.aws.amazon.com/s3"/) AWS object storage service and [Amazon CloudFront](https://aws.amazon.com/cloudfront/) AWS content delivery network (CDN) service, which are used by AWS Amplify for object storage and hosting features under the hood.

**_Developer Experience_**: Provides a platform-agnostic approach, enabling easy configuration of the build process for different target platforms.

**_Business Value_**: Expands the user base, maximizes revenue opportunities, and ensures a consistent user experience across devices.

## 6. Attract new players (Hosting)

Congratulations, you have created your first multiplayer feature with AWS Amplify and the Godot Engine!

You have learned how to handle authentication, persist data, and store your game build on AWS in a few clicks or lines of code.

You have seen that AWS Amplify offers web hosting capabilities out of the box. You can now try to attract new players to your game by creating a website and showing the leaderboard to invite new players to join your game and squash the most creeps they can!

We have created a full working sample to help you build your web site and display the leaderboard in the web application. You just have to deploy the [AWS Amplify Godot Engine Sample](https://github.com/aws-samples/amplify-godot-engine-sample) to understand how you can create your own.

**_Developer Experience_**: Provides web hosting capabilities out of the box, allowing you to create a website to attract new players.

**_Business Value_**: Enables you to reach a wider audience and showcase your game's features, driving player growth and engagement.

## 7. Extend the game with custom features (AWS CDK)

AWS Amplify offers [various tutorials](https://docs.amplify.aws/react/build-a-backend/add-aws-services/) to add more features to your backend.

AWS Amplify is built on and can be easily extended with [AWS Cloud Development Kit (AWS CDK)](https://docs.aws.amazon.com/cdk/v2/guide/home.html). The AWS CDK is an open-source software development framework for defining cloud infrastructure in code and provisioning it through AWS CloudFormation. You can also create your own backend components with AWS CDK and deploy them with AWS Amplify.

**_Developer Experience_**: Provides the ability to extend the backend with custom features using the AWS Cloud Development Kit (AWS CDK).

**_Business Value_**: Enables you to build and deploy custom backend components, unlocking endless possibilities for feature expansion and game enhancement.

<!---------------------------------[ Buttons ]--------------------------------->

[Create Button]: https://img.shields.io/badge/Create_repository_from_template-000000?style=for-the-badge&logoColor=white&logo=github
[Create Link]: https://github.com/new?template_name=amplify-godot-engine-template&template_owner=aws-samples&name=amplify-godot-engine-template&description=My%20Amplify%20Gen%202%20Godot%20Engine%20Application

[Deploy Button]: https://img.shields.io/badge/Deploy_to_AWS-412A6A?style=for-the-badge&logoColor=white&logo=awsamplify
[Deploy Link]: https://console.aws.amazon.com/amplify/create/repo-branch