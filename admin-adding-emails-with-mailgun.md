This article is for when an administrator needs to add an email to `user@domain.com`, in this example `username@jamhacks.ca`.    
The chosen email service is [mailgun](https://mailgun.com).

1. **Login**    
Sign in using the sjam cs club email and password. At this version of the documentation, we store the email and password in our [lastpass](lastpass.com) account.

2. **Create route**
A route _routes_ a match to some function.    
In this case, an email (`user@domain.com`) to a forward (`forward("personal@gmail.com")`).     
Click on [Routes Tab> Create Route](https://app.mailgun.com/app/routes/new) to get to the Create route form. From there, Select the expression type "Match Recipient".    
This while match the recipient email you input to the "function" you input. Check forward, next to actions and paste the user's personal email in the textbox.    
 **IN THE CASE OF JAMHACKS** don't forget to append `,records@jamhacks.ca` to the end with **no space** 
Set the priority to 10, click "Create Route" and the route should be set up!

3. **Create SMTP Credentials**
These credentials are what the user will input to their personal email, so they may respond and send emails as `user@domain.com`.    
Go to [Domains>_Your chosen domain_>Manage SMTP Credentials>New SMTP Credentials](https://app.mailgun.com/app/domains/jamhacks.ca/credentials)    
Input the user's preferred contact name and a [generated password](https://lastpass.com/generatepassword.php)    
Note that **When the user inputs their username, it will be `user@domain.com`, not simply `user`**

4. **Notify the User**
As per this version of the documentation, we user slack from our team messaging.    
Here's a simple template for telling the user their credentials, and how to enter them into gmail.
```markdown
SMTP Credentials:
Username: `USERNAME HERE`
Password: `PASSWORD HERE`
For steps to set up the email, go to https://github.com/sjamcsclub/documentation/wiki/Setting-up-Gmail-to-send-from-your-@jamhacks.ca-email
```

Now you're finished! For any questions, please email calderwhite1@gmail.com