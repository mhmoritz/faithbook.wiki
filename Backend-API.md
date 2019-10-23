This page describes the API of the backend.

The backend is a "serverless" REST API deployed to AWS Lambda with [Zappa](https://www.zappa.io/) and distributed via [Cloudfront](https://aws.amazon.com/cloudfront/). You can find the endpoint [here](https://dv2dt9p1r9xgg.cloudfront.net/).

BibleFeed is a classic [JAM-stack](https://jamstack.org/) project. The website delivered to the end user via static file hosting does not contain content (like feeds, titles or translations) but calls the backend API to fetch it directly to the user's device.

The following section describes the API so that every developer has an overview about which routes are available and what data they return.

## Routes

### `/`
### `/init`
### `/translationsAndTitles`
### `/feed`
### `/translations`
### `/allCategories`