# These are the steps to configure webhook on Github

1. Go to Github Repository you want to set up the webhook for click on settings and then on webhook.

2. Click on **Add Webhook** button

3. Add the **Payload URL** which should look like this **http://<domain_name>/api/v1/sources/{source_name}/webhook** (copy the webhook url from SaaS console present under the CI/CD tab)

4. Select **Content/Type** as **application/json**

5. Add Secret **Note-This Secret should same as the organization name which we use in user registration**

6. Which events would you like to trigger this webhook?
   Select:Just the push event.

7. Make Sure the active box is checked

**Note: Wehbook is triggered only when you make changes to the branch that you specified while deploying your application**