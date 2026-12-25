# AWS IAM Exercises

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** AWS IAM Identity Center


## Exercise 1: Choosing the Right Identity Source

##  Steps I followed:
1. Logged into AWS IAM Identity Center.
2. Navigated to Settings, then Identity Source.
3. Selected Identity Center Directory (the other 2 options available being Active Directory and External identity providers).

##  Proof of Work:
[Screenshot](https://ibb.co/tPk3H2Lm)


## Exercise 2: Creating a User

##  Steps I followed:
1. Accessed AWS IAM Identity Center left panel.
2. Selected "Users" and then "Add".
3. Created the user "test_user2025".
4. Made sure the account is activated and that I could log in without any issues.

 ##  Proof of Work:
Screenshots: [1](https://ibb.co/4nYTwVcw) and [2](https://ibb.co/C3hDsxPB)


## Exercise 3: Creating a Group and Adding a User

##  Steps I followed:
1. Accessed the AWS IAM Identity Center left panel.
2. Selected "Groups" and then "Add".
3. Created the group "party people".
4. Added the newly created user to the group.

##  Proof of Work:
[Screenshot](https://ibb.co/ZRcc7Gcv)


## Exercise 4: Creating a Permission Set and Applying the Permission Set to the AWS Account

## Steps I followed:
1. Accessed the AWS IAM Identity Center left panel.
2. Clicked on Permission sets under the AWS Accounts section.
3. Chose the option Create permission set.
4. Selected AdministratorAccess (for full admin access).
5. Added the configuration to the user emilia.mat (my administrator user) in the AWS accounts section
6. Selected test_user2025 and assigned the previously created AdministratorAccess permission set to the user.
7. Clicked **Assign** to apply the permission.

##  Proof of Work:
Screenshots: [1](https://ibb.co/BSMYb69) and [2](https://ibb.co/RkFhKbsy)
   
> **Note:** AdministratorAccess was used for this practice exercise only. In a real environment, users should get only the permissions they need (least privilege).

## Exercise 5: Creating an IAM Policy Using the Visual Editor and adding it to the user

## Steps I followed:

1. Accessed Identity and Access Management (IAM), from there I chose Policies and Create policy.
2. Chose the Visual editor.
3. Selected S3 as the service.
4. Chose the actions ListBucket and GetObject to grant read-only access to S3.
5. At resources I chose "all".
6. Named the policy `S3-ReadOnly-Access` and created it.
7. Applied the policy to the IAM user `test_user2025`.

> **Note:** This IAM user is separate from the IAM Identity Center user with the same name created in Exercise 2. Identity Center users get their permissions through permission sets.

 ##  Proof of Work:
Screenshots: [1](https://ibb.co/GfgfbpqF), [2](https://ibb.co/99v1VRnw) and [3](https://ibb.co/LXS7TcnW)
