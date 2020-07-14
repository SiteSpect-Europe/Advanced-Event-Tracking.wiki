## Setting up dev environment
To start developing, checkout the repository and run npm install:

```
git clone https://github.com/SiteSpect-Europe/Advanced-Event-Tracking.git

cd Advanced-Event-Tracking

npm install
```

## Updating the script
When making changes to the script, you need to manually update the version number in the package.json.

After updating the version number, run the following command to generate a new minified version of the script:
```
npm run build
```
This will minify the script, and add the latest version number to the minified version.

## Validating if your changes work
To test this script, open 'index.html' in a browser, and click the 'Init test' button on the top right. 

**This only works after a fresh reload with no user input. If anything is clicked, this test will fail!**

## Developing
The index.html can also be used to validate your changes while developing. Change the script reference to /tracking.js instead of /tracking.min.js. When running the tests, do set this back so we are actually testing the code that will be deployed.

## Be aware of deployed environments
This script is deployed in all kinds of environments, where the visitor can have a fairly old browser. Keep in mind while developing that we support at least ie9+, so watch out for recent JS functions, and run the automated test in an IE9 (emulated in IE11) browser before deploying. 

After pushing the new changes to the repository, you can use the following URL to test on different machines/environments:
https://sitespect-europe.github.io/Advanced-Event-Tracking/