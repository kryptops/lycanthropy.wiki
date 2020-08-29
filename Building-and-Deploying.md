## Building Agents

Once you have a campaign and an associated operator, it's time to start building agents. 

A few notes on agent builds:
 - Any user of lycanthropy can build an agent
 - Agent builds are designed to be deployed on one asset only
 - It is not advisable to expose the build endpoint when deploying your agents to a network

## Running builds

1. execute 'use manage'
2. execute 'load build.run'
3. execute 'set batch <desired batch size>'
4. execute 'set campaign <campaign name>'
5. execute 'run'

![](https://raw.githubusercontent.com/kryptops/lycanthropy/master/images/lytty_build.PNG)

The build will be sent to the backend and staged for your retrieval. You will receive the url which can be used with curl or in a browser to retrieve your build. You will need to change the url slightly to point to your https api server. When you navigate to the endpoint you should see a page that looks something like this:

![](https://raw.githubusercontent.com/kryptops/lycanthropy/master/images/lycanthropy_build_page.PNG)

The build identities are sequential, so just download whatever the next one is (i.e., if you've downloaded up to buildID 4, but haven't pulled build 5 yet, specify buildID=5). 

If the next build is in queued instead of finished, the gradle build is in progress and you'll need to check back later.

## Deploying Builds

Lycanthropy currently does not support deployment over the ns daemon. It is recommended that you deploy the agent embedded in a dropper if you are concerned about your ability to reach out over HTTP/S.

It is best practice to deploy agents in a 1-to-1 configuration. The deployment config is designed to randomize encryption settings and C2 passwords by build to complicate compromise and detection scenarios. Additionally, agent builds currently do not support multiple simultaneous deployments of the same build.

