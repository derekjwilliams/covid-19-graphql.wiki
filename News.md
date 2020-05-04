#News About covid-19-graphql

## COVID Relief Coalition



Stanford has invited us to participate in the Coalition, and is paying for hosting the service on AWS.  Our goal is to have the service live the week of May 10th.  

Our page on The Coalition's site https://collective.round.glass/covid-graphql/about

We will be restricting access initially with an API key, send us a request in issues and we will get back to you with details. Longer term we will be allowing anyone that can authenticate with OAuth (e.g. Github or Google).


## Status of Data

Data from Johns Hopkins, Apple Mobility, and Google is not in the repo. This data will be updated daily, but you can also run the data loaders found in the '*/process-data' folders.  The SQL scripts can be found in the '*/init' folders under 'db', 'google-mobility-db', and 'apple-mobility-data.db', these are updated when the data loaders are run, e.g. 'from google-mobility-db/process-data/' run: 'node simpleSqlCreate.js'


