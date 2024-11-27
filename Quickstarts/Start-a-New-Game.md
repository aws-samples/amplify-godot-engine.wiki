# Start a New Game - Quickstart

We've created a starter Godot Engine application to help you get started faster. 
It uses the [First 3D Game](https://docs.godotengine.org/en/stable/getting_started/first_3d_game/) presented in the Godot Engine documentation. 
First, you will create a repository in your own GitHub account, using our starter Godot Engine template.

## 1. Create the GitHub repository
Use our starter template to create a repository in your GitHub account. 
This template scaffolds your Godot Engine starter project with Amplify back-end capabilities.

[![Create Button]][Create Link]

*Note: Open the link in a new tab to keep this page visible*

Use the form in GitHub to finalize your repo's creation.

![](Images/create-repository.png)

Choose an owner and change the project description with whatever you want and Click on the Create Repository button.

## 2. Deploy with AWS Amplify
Now that the repository has been created, deploy it with Amplify.

[![Deploy Button]][Deploy Link]

*Note 1: You should [create an AWS](https://signin.aws.amazon.com/signup?request*type=register) account and [log-in](https://console.aws.amazon.com/console/home) before deploying the repository on AWS Amplify._

*Note 2: Open the link in a new tab to keep this page visible*

### 2.1. Create the required service role
Before proceeding with the deployment, you need to create a service role:

1. Navigate to [IAM Roles creation page](https://us-east-1.console.aws.amazon.com/iam/home?region=eu-west-3#/roles/create)
2. In **Use case**, select **Amplify** and click **Next**
3. Choose role name "amplify-godot-engine" and click **Next**
4. Click **Create Role**

### 2.2. Open the AWS Amplify console
Select GitHub. After you give Amplify access to your GitHub account via the popup window, pick the repository and ```main``` branch to deploy. Make no other changes and click through the flow to Save and deploy. Click on the "Next" button.

![](Images/deploy-aws.png)

### 2.3. Select the GitHub repository
Select the GitHub repository you have just created. If the project does not appear, you should update your GitHub authorizations and add the newly created project to your GitHub permissions. Click on the "Next" button.

![](Images/select-repository.png)

### 2.4. Select a custom build image
Copy the latest Godot Engine build image: ```public.ecr.aws/f7u9w0t1/amplify-godot-engine:4.3``` in the application advanced settings. Click on the "Next" button.

![](Images/select-custom-build-image.png)

Note: You can choose other Godot Engine Custom Build Images from the [AWS ECR repository](https://gallery.ecr.aws/f7u9w0t1/amplify-godot-engine/).

### 2.5. Configure service role
Under **Service role**, select "Use an existing service role" and choose the role we created earlier: "amplify-godot-engine"

### 2.6. Review settings and deploy game
Review all the settings, check the custom build image. Click on the "Save and Deploy" button.

![](Images/review-settings-and-deploy-game.png)

## 3. View deployed game
When the build completes, visit the newly deployed branch by selecting "Visit deployed URL". 

![](Images/visit-deployed-url.png)

Since the build deployed the First 3D game tutorial, you will be able to play to "Squash the Creeps". 

![](Images/play-the-game.png)

## 4. Next steps
- [Deploy a game and a web site](Deploy-a-game-and-a-website)

<!---------------------------------[ Buttons ]--------------------------------->
[Create Button]: https://img.shields.io/badge/Create_repository_from_template-000000?style=for-the-badge&logoColor=white&logo=github
[Create Link]: https://github.com/new?template_name=amplify-godot-engine-template&template_owner=aws-samples&name=amplify-godot-engine-template&description=My%20Amplify%20Gen%202%20Godot%20Engine%20Application#
[Deploy Button]: https://img.shields.io/badge/Deploy_to_AWS-412A6A?style=for-the-badge&logoColor=white&logo=awsamplify
[Deploy Link]: https://console.aws.amazon.com/amplify/create/repo-branch