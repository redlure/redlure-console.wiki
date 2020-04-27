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

## Creating a New Campaign