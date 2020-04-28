The campaigns page is used to create and manage new phishing campaigns within the workspace. Each campaign has a status and several functions are available for each campaign.

### Campaign Statuses
Each campaign has a single status at any given point in time. The statuses are:
* Scheduled - The campaign is scheduled to be run. (Campaigns that are supposed to start immediately will show this status for several seconds before starting.)
* Active - The campaign is running (worker has begun hosting) and emails are in the process of sending or sent.
* Completed - The campaign has been already been run and killed.
* Start time missed (server outage) - The console was down at the time the campaign was supposed to start. (If the console is taken down and restarted before a previously scheduled campaign is supposed to run, it will be reinserted into the job queue on console startup.)
* Error - The campaign attempted to start, but a process was already bound to the selected port on the worker.

### Campaign Functions
Each campaign has the following functions (buttons):
* Configs - Shows most of the settings chosen when configuring a new campaign. Configurations can not be chosen in retrospect.
* Clone - Starts the configuration of a new campaign, with most of the options pre-filled with selections from the chosen campaign.
* Kill (only active campaigns) - Kills the webserver process running on the redlure-worker and deletes campaign templates from disk on the worker.
* Delete - **This will delete your campaign and all associated objects (i.e. results, events, form data) from the database permanently.** If a campaign is scheduled, this will remove the job from the queue. If a campaign is currently active, it will first kill the campaign, then delete it, and remove any pending jobs from the queue (scheduled emails will not continue to send after deletion).

# Creating a New Campaign
Campaign creation settings are organized into three groups: server options, scenario options, and sending options.

### Server Options
* Domain - Choose the domain added on the `Domains & Servers` page that will be used. This will affect the URL in the phishing email. If SSL is used, the specified certs for this domain will also be used.
* Server - The redlure-worker the phishing site will be hosted on. IP must line up with the IP of the chosen domain.
* Port - The port the chosen redlure-worker will host the phishing site on.
* SSL - Uncheck the SSL box to host over plain HTTP.

Once all settings are selected and the :arrow_right: button is clicked, redlure will verify that the domain resolves to the IP of the selected redlure-worker and (if SSL is selected) that the specified cert/key file paths exist on the redlure-worker. You will not be able to advance if either of these checks fail. redlure does not check if the chosen port is already in use on the selected worker (This can be manually checked on the `Domains & Servers` page).

### Scenario Options
* Name - Name of the campaign.
* Email - Email body template that will be sent.
* Pages - HTML template(s) to host. `Page 1` is a required selection, subsequent pages are optional.
* Redirect URL - Optional setting. URL that visitors will be sent to after submitting the last form in your selected pages.
* Payload - Optional setting. Select a payload previously uploaded to your worker (on `Domains & Servers` page) that can be referenced in your email and page templates.
* Payload URL - Optional setting. The trailing URL path the worker will host the selected payload on.

### Sending Options
* List - The target list which will receive the phishing email.
* Profile - The mail configs used to send the emails.
* Batch sending (Send _ Emails Every _ Minutes) - Optional setting. If configured, emails will be sent in groups (i.e. send 5 emails every 30 minutes). If this is left blank, the default is to send all emails at once.
* Start Time - Optional setting. Schedule the campaign to start at a future date and time. Time must be local to the console's time (shown below the currently set date/time). If left blank, the default is to schedule the campaign to run 8 seconds in the future.