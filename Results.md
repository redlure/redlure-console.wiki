The results page shows your overall statistics for campaigns run in the current workspace. By clicking on any of the tracked categories (i.e. Sent, Clicked, etc.) you can see a table with details. Clicking a row in any of these tables will drill down so you can see specific event details for the target.

Tracked categories are defined below:
* Error - Email tied to these result objects failed to send. Likely indicative of a profile (SMTP) configuration issue.
* Scheduled - Emails tied to these results objects have not sent yet, but are in the queue to send.
* Sent - Emails tied to these result objects have sent. (This category's value is equal to the sum of the values for Unopened, Opened, Clicked, Downloaded, and Submitted.)
* Unopened - A unique GET request tied back to these result objects has not been received for the hosted 1x1 pixel image contained in the sent emails.
* Opened - A unique GET request tied back to these result objects has been received for the hosted 1x1 pixel image contained in the sent emails.
* Clicked - A unique GET request tied to these result objects has been received for at least one hosted phishing page.
* Downloaded - A unique GET request tied to these result objects has been received for the configured payload URL.
* Submitted - A unique POST request tied to these result objects has been received.

The five categories below Sent (to the right of Sent in the client UI) are exclusive, as in one result object cannot fall into more than one category (i.e. results in Clicked will not also appear in Opened). This is my preferred method of statistic tracking as it allows for easy visuals in reporting. Obviously, if a user has submitted form data, they have previously opened the email and clicked a link.

## Captured Form Data
The credential vault contains form data submitted by your phishing targets. Click a row to drill down to the actual form values that were submitted.

redlure will also capture data submitted without a tracking ID (submissions that do not trace back to one of your targets). This data is visible by clicking the anonymous forms button.