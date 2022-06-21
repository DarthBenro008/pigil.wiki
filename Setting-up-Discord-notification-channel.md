# Setting up Discord Notification Channel

1. Go to your discord server
2. Click on the Edit Channel on any Channel of your server
  ![edit](assets/disc_edit_channel.png)
3. Click on `Integrations`
   ![integrations](assets/disc_webhook_menu.png)
4. Click on `Create a Webhook`
5. Configure your webhook as shown in the picture
   ![webhook](assets/disc_webhook_config.png)
6. Click on `Copy Webhook URL`
7. Click on `Save Changes`
8. Open your terminal
9. Type in `pigil bumf discord`
10. Paste your discord webhook URL you just copied
11. Type in `pigil bumf channels` and ensure `discord` is selected
    ![pigil_disc](assets/pigil_disc.png)
12. Voila! Pigil will send an message to the selected channel when an process fails!