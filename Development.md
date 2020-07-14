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

The index.html can also be used to validate your changes while developing.

**This only works after a fresh reload with no user input. If anything is clicked, this test will fail!**