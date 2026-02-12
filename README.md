# Cloud-Security-with-AWS-IAM
n this project, I will demonstrate how to use AWS Identity and Access Management (IAM) to control access to AWS resources while launching and managing an EC2 instance. I’m doing this project to learn how authentication and authorization work in AWS, how to create IAM users, groups, and policies, and how to securely manage access to cloud resources.
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)

**Author:** sabastinemc@gmail.com  
**Email:** sabastinemc@gmail.com

---

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate how to use AWS Identity and Access Management (IAM) to control access to AWS resources while launching and managing an EC2 instance. I’m doing this project to learn how authentication and authorization work in AWS, how to create IAM users, groups, and policies, and how to securely manage access to cloud resources.

### Tools and concepts

Services I used were:
Amazon EC2 – to launch and manage virtual servers
AWS Identity and Access Management (IAM) – to create users, groups, and policies
IAM Policy Simulator – to test and verify user permissions
AWS Account Alias – to simplify login for IAM users
Key concepts I learnt include:
How to launch and manage EC2 instances for development and production
How to create IAM policies to control access to specific resources
How to create IAM users and groups to manage permissions securely
How to test IAM permissions safely using the Policy Simulator
Understanding Effect, Action, and Resource in JSON IAM policies
How to grant limited access to users without compromising sensitive production resources
The importance of least privilege for security in AWS environments
This project taught me how to securely manage user access and permissions in AWS while keeping development and production environments properly separated.

### Project reflection

This project took me approximately 30 minutes. The most challenging part was writing and testing the IAM policy to ensure the intern could access only the development instance while being blocked from production. It was most rewarding to see the IAM user successfully log in and safely manage the development instance, knowing the permissions were correctly configured.

---

## Tags

### What I did in this step

In this step, I will launch two Amazon EC2 instances because they provide scalable computing power that helps handle increased website traffic and ensures the application can perform reliably during the busy holiday season.

### Understanding tags

Tags are like labels you can attach to AWS resources for organization. Tagging helps us with identifying all resources with the same tag at once (they are useful filters when you're searching for something), cost allocation, and applying policies based on environment types. You'll see the last point about policies in action soon!

### My tag configuration

The tag I’ve used on my EC2 instances is called Environment (Env). The value I’ve assigned for my instances are; production for the production instance and development for the development instance

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will create an IAM policy that grants access only to the development EC2 instance because this allows the intern to safely work and test changes in the development environment without risking accidental actions on the production instance.

### Understanding IAM policies

IAM Policies are rules for who can do what with your AWS resources. It's all about giving permissions to IAM users, groups, or roles, saying what they can or can't do on certain resources, and when those rules kick in.

### The policy I set up

For this project, I’ve set up a policy using JSON because it provides a structured and standardized way of defining my permissions.

### Policy effect

I’ve created a policy that allows full access to EC2 actions only on instances tagged with Env = development, while restricting access to production instances and preventing the creation or deletion of EC2 tags, ensuring the intern can work safely in the development environment without impacting production resources.

### Understanding Effect, Action, and Resource

The Effect, Action, and Resource attributes of a JSON policy mean:

Effect: Specifies whether the policy allows or denies access to an action. It determines the outcome of the permission (for example, Allow or Deny), with Deny always taking priority.
Action: Defines what actions are being controlled by the policy, such as starting, stopping, or describing EC2 instances.
Resource: Specifies which AWS resources the actions apply to, such as specific EC2 instances or all resources (*).

---

## My JSON Policy

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will create an AWS Account Alias because it provides a simple, custom login URL that makes it easier for IAM users (like the intern) to sign in to the AWS account without using the long, numeric account ID.

### Understanding account aliases

An Account Alias is a friendly name for your AWS account that you can use instead of your account ID (which is usually a bunch of digits) to sign in to the AWS Management Console.

### Setting up my account alias

Creating an account alias took me less than a minute. Now, my new AWS console sign-in URL is https://nextwork-alias-mcdonald.signin.aws.amazon.com/console

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will create an IAM user group for interns and then create an IAM user for the new intern, because this allows me to securely give them their own login credentials and manage their permissions centrally through the group, without granting them access to sensitive production resources.

### Understanding user groups

IAM user groups are a collection/folder of IAM users. It allows you to manage permissions for all the users in your group at the same time by attaching policies to the group rather than individual users.

### Attaching policies to user groups

I attached the policy I created to this user group, which means all users added to the group automatically inherit the permissions defined in the policy, allowing interns to access and manage only the development EC2 instance while keeping production resources restricted.

### Understanding IAM users

IAM users are the people that will get access to your resources/AWS account, whereas user groups are the collections/folders of users for easier user management.

---

## Logging in as an IAM User

### Sharing sign-in details

The first way is to download the user’s sign-in credentials (username and temporary password) and securely share them with the user. The second way is to manually copy the sign-in URL, username, and temporary password and share them through a secure channel.

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed that some dashboard panels and actions were showing “Access Denied”. This was because the IAM policy I attached only grants access to the development EC2 instance and restricts access to production resources, so the user can only see and manage what they’re allowed to.

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will log in to AWS using the intern’s IAM user and test their access to both the development and production EC2 instances because this confirms that the permissions are correctly configured, allowing access to the development environment while restricting access to production.

### Testing policy actions

I tested my JSON IAM policy by attempting to stop, and view both the development and production EC2 instances, confirming that I could manage the development instance but was denied access to the production instance.

### Stopping the production instance

When I tried to stop the production instance, I received an “Access Denied” error (a red banner). This was because the IAM policy attached to my user only allows actions on EC2 instances tagged with Env = development and explicitly prevents access to production resources, so I don’t have permission to stop the production instance.

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, when I tried to stop the development instance, the action succeeded and I was able to stop the instance. This was because the IAM policy grants full EC2 permissions for instances tagged with Env = development, allowing me to manage the development environment safely.

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I'm going to find a different way to test user permissions because directly performing actions on live EC2 instances can disrupt other engineers’ work and affect users, especially if you accidentally stop or delete something important. Using the IAM Policy Simulator allows you to safely validate policies and see what a user can or cannot do without touching real resources, making testing faster, safer, and risk-free.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is a tool that lets you test and validate IAM policies without performing actions on real AWS resources. It’s useful for checking what permissions a user or group has, ensuring policies work as intended, and preventing accidental disruption to live resources.

### How I used the simulator

I set up a simulation for my intern IAM user trying to perform actions on the development EC2 instance. At first, the simulation results showed denied access for the development environment. This was because the policy applied to all resources across all instances without specifying the Env = development tag. After I adjusted the policy to target only instances tagged with Env = development, access was granted, and the user could perform the intended actions.

![Image](http://learn.nextwork.org/triumphant_silver_zany_torea/uploads/aws-security-iam_069d8a621)

---

---
