## Setting up the CLI

Once you have installed the server, you will need to add a first operator and campaign. Login with the admin credentials you created during server setup and complete the following steps

### [1] Create User

1. execute 'use manage'
2. execute 'load add.user'
3. execute 'set roles operator'
4. execute 'set username <username desired>'
5. execute 'run'

![](https://raw.githubusercontent.com/kryptops/lycanthropy/master/images/lytty_setup_user.PNG)

Lycanthropy will auto-generate a password for the user (which you should save). Some commands for lycanthropy's control view are restricted to operators, so you will need this password to interact with agents that call back to your server.

### [2] Create Campaign

1. execute 'use manage'
2. execute 'load add.campaign'
3. execute 'set operators <username from before / comma-separated list of operators>'
4. if desired, execute 'set name <name for campaign>'
5. execute 'run'

![](https://raw.githubusercontent.com/kryptops/lycanthropy/master/images/lytty_setup_campaign.PNG)

If you did not specify a name for the campaign, lycanthropy will generate one and spit it out for you to use. This campaign acts as a partition for data and a parent object for agents. You will definitely need the name of the campaign in future, so don't forget what it gave you.