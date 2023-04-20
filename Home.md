Welcome to the aws-awsOrganisation wiki!

AWS Organizations is an account management service includes account management and consolidated billing capabilities that enable you to better meet the budgetary, security, and compliance needs of your business. As an administrator of an organization, you can create accounts in your organization and invite existing accounts to join the organization

What does AWS Organisation Offers
1) Centralised Management of All Accounts
2) Consolidated Billing for All Member Accounts
3) Hierarchical Grouping of Accounts that meet
* > Budgetary 
* > Security 
* > Compliance Needs
4) Policies to Centralised Control over the AWS services and API Actions that each account can access
5) Policies to centralise tags across the resources in your organisation account
6) Policeis around how aws AI and ML can collect and store data
7) Integration and support for AWS Identity and Access Managment
8) Integrate with other AWS Servicess
9 Global Access
10) Data Replication that is eventually consistent
11) Free to use 

AWS Organization is a product which allows large Organization to manage AWS accounts in a cost effective way.
Without AWS Organization large organisations will have to have own pool of IAM users and seperate payment methods. 
Take standard AWS account (The default Account when account created is referred to as standard AWS Account)
Create AWS Organization with the standard AWS Account i.e Using standard account to create the organisation. 
The standard AWS Account that was used to create the AWS Organization will become the Managment Account of the Organisation.(Or Master Account)
Using Management Account we can invite other existing standard AWS Accounts into the organization. Since the invite is sent to Existing account, the accounts need to approve the Invite to join the Organisation.
The standard Account will become part of AWS Organization. When standard AWS Accounts join the AWS Organization they change from being standard account to member accounts of that Organization. 
Organization can have one or more managment account and zero are more Member accounts. 
A structure can be created with in the AWS Organization via the Management account and Member Accounts. This will be useful If we want to group with Business Units, Function or development, stage, production  etc. 

The structure with in AWS Organization is Hierarchical which is an Inverted Tree. At the top of the tree is the root container of the Organization (Nothing to confuse with Root user which is the Admin Account of AWS Account)
Organizational root is just the container with in the AWS Organization which can contain AWS Accounts which means Member accounts and Managment Accounts. 
Organization Root will also contains other containers which are known as Organizational Units or OU. These Organizational Units will contain Member Accounts or Management Accounts or they can contain other organisational units so that we can build complex AWS account structure with in AWS Organizations. You have the root container at the top and potentially multiple level of Organisational units. 

AWS Root user is specific to every aws account we create which can be logged in and perform some activities'

Organizational Root is just the top of the tree with in the AWS Organization which is the top level of Hierarchical structure which allows to manage aws a/c with in Orgs. 
Important feature of AWS Organisation is the consolidated Billing 
When Member accounts have their own billing information with adding member account to AWS Organization this changes. 
Individual Billings are removed for the member accounts from the organisation and member account will pass to Management account which is called Payer Account (Master A/C, Management A/C or Payer Account)  
With single consolidated billing we get the single monthly bill which is contained with in management account. One billing account with in the Organization. 
With AWS certain servicess will come cheaper with more usage you have and can pay in advance in exchange of cheaper rate

With Organization the benefits with reservation and volume discounts are pooled. Organization can benifit as a whole for the spending of each of the AWS accounts with int he Organization. 

They also have a feature called SCP (Service Controlled Policies) 

For existing account we need to Invite them
For new account creation with in Organization is a single  step by creating account
Using an AWS Organization changes what is called the best practice in terms of user loggins and permissions. With Orgnisations we dont have to have IAM users inside every single AWS account instead IAM roles can be used to allow IAM users to access other AWS accounts 

Architecturally we can have separate member account to log in instead of using management account,. 
Architecture pattern is to contain single AWS account which contains all of the Identities which are logged into. 

Larger enterprises  can have there own Identity systems and they want to use there own Identity and use Identity federation to log into designated log in account using a feature called roll switch. From then we can use this account with these Org Identities and User features called role switch. Role switch from this account into other member account of the organisation. behind the scene these assume roles with other aws accounts. 

Assuming the roles with other accounts so that you can log in directly with log in account with IAM Identities or you use Identity federations to gain access to this particular login account and you can role switch from the log in account to other account with in the Organization and behind the scene its essentially assuming the role which is inside the other aws accounts this is how essentially manage identities using aws organisation, 

