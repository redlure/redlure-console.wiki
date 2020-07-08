### The redlure Ecosystem
redlure is meant to be a scalable phishing solution and there are several components that need to be setup before you are ready to start phishing. Each repository has a wiki with installation instructions for the corresponding component. This is the order I would install each in:
1. Setup a redlure-console (this repo). __You only need one of these for your environment.__ Once installed, you will be prompted to setup a passphrase for database encryption - do not lose this.
2. Setup a [redlure-client](https://github.com/redlure/redlure-client) to interact with your redlure-console. This can be run on the same server as your console. __You only need one of these for your environment.__ Once you've pointed the client to the console and logged in, navigate to the `Domains & Servers` page. Note your API key for setting up workers.
3. Setup [redlure-workers](https://github.com/redlure/redlure-worker) to be managed by your console. __You will likely want several of these for your environment.__
4. From the client, on the `Domains & Servers` page, add each of your redlure-workers and click the refresh button to make sure they appear online.
***
### Table of Contents  
[Installation](Installation)                                       
[Recommended Firewall Setup](Recommended-Firewall-Setup)

#### Components
[Domains & Servers](Domains-&-Servers)                     
[Users & Roles](Users-&-Roles)               
[Workspaces](Workspaces)                
[Results](Results)      
[Campaigns](Campaigns)                                    
[Emails](Emails)                 
[Pages](Pages)                
[Target Lists](Target-Lists)              
[Profiles](Profiles)        

## Potential TODOs
- [ ] Office365 Safe Links bypass (securityweek.com/phishers-use-new-method-bypass-office-365-safe-links)
- [ ] Add ability for workers to act as mail relays so that the redlure-console IP doesn't get burned if sending through mail infrastructure other than your own 
- [ ] Add flexibility to workers to allow for different HTML templates (payload phish vs cred phish) based on the User-Agent it sees
- [ ] Add ability to specify known IP ranges of defensive products (MS, Proofpoint, etc.) and allow workers to redirect these IPs to harmless sites instead of phishing sites
