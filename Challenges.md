# Challenges

## Intro
Here are the challenges I encountered while working on the development and staging phase and how I resolved those with some references and documentation to support the resolutions implemented.

### 1. Staging Deployment (Around 1st week of December)
After I updated Angular CLI and Node versions to their most recent versions and ran `ng build`, I got a build failed message, particularly in peer dependency conflicts. The solution to resolve the failed build is to pass either `--force` or `--legacy-peer-deps` to the `NPM_Flag` environment variable in Netlify Settings so once the `npm install` runs in the terminal at the build time, one of the flags will run through. Here is the [reference](https://docs.netlify.com/configure-builds/troubleshooting-tips/)

### 2. NG2-PDF-VIEWER
