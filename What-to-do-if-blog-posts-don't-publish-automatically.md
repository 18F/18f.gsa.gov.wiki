First, this is probably OK. Don't panic. It's not your fault. The site didn't rebuild because of how [we use GitHub and "webhooks" to publish the site.](https://18f.gsa.gov/2014/11/17/taking-control-of-our-website-with-jekyll-and-webhooks/) Webhooks work by sending a small message to the website that tells it to pull the latest code down and rebuild itself. Normally that's totally cool. But those messages are only as small as the pull requests. A large pull requests can turn a small message into one that is too big and the site will stop the rebuild process.

Now, how to fix it. The short answer is, you need to "resend" one of the old messages that did work. Here's how to do it:

1. Log in to GitHub and go here: https://github.com/18F/18f.gsa.gov/settings/hooks (you might have to enter your password again, do it!)
1. You should see a screen like this:

    ![The webhooks settings screen](assets/settings-webhooks.png)
    Listed here are the URLs for the staging and production servers. Click on the one you want to rebuild.
1. Now you should be on a Screen that says **Manage webhook** at the top, scroll down to a section called **Recent Deliveries**
   Each row in this table represents a webhook that was sent to the website. And if you click on one of them, you'll see the full message GitHub sent to the website. This is called the **Payload** and it starts like this:

    ```json
    {
        "ref": "refs/head/branch",
    ```

1. Click through each hook until you find one where `branch` is either `staging` or `production`
    It should look like this:
    ![A webhook to hit the staging server](assets/webhook-staging.png)
1. When you find one, click the Redeliver button at the top of the table.
1. Wait a few seconds and refresh the website, you should see the site redeploy.
