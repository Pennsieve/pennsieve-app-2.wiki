## Hosting

The app is hosted on [S3](https://aws.amazon.com/s3/), and distributed by [Cloudfront](https://aws.amazon.com/cloudfront/).

## Preparing a Release Branch

* Checkout the `main` branch
* [Generate the CHANGELOG.md file](https://github.com/Blackfynn/blackfynn-app/wiki/CHANGELOG#generate-file)

## Test

### Pull request
Create a pull request for the `main` branch. Jenkins is polling the `main` branch for any new changes, and then runs the build.

## Production

### Pull request
Create a pull request for the `prod` branch. Jenkins is polling the `prod` branch for any new changes, and then runs the build.

This pull request requires approval from another engineer before being able to merge.