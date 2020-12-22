# Deploying vanilla JavaScript with Firebase

Firebase is a Google Backend as a Service (BaaS) provider which makes deploying JavaScript projects easy and [free-until-you-get-big](https://firebase.google.com/pricing/).

## Shout-out

📹🔥 Thanks to [Fireship](https://www.youtube.com/watch?v=q5J5ho7YUhA) for providing informative tutorials on YouTube. The Fireship tutorial for Firebase will get you setup not only with static hosting, but also user authentication with Google, a NoSQL database, and database rules.

### 🔗 **[Go to Fireship tutorial on YouTube](https://www.youtube.com/watch?v=q5J5ho7YUhA)**

However, if you are only interested in hosting static files, then here are the main steps needed for hosting and deployment.

## Create a Firebase Project

### 🔗 Link to the [Firebase console](https://console.firebase.google.com/u/0/)

You will need to add Firebase scripts to your HTML document.

1. Create a new project on the console.
1. Unless you really want Google Analytics, untoggle "Enable Google Analytics for this project".
1. On the "Get started by adding Firebase to your app", select the "Web" button, `</>`.
1. Name your app and click "Next".
1. Copy-paste the "Add Firebase SDK" code into the `/public/index.html` file _"into the bottom of your `<body>` tag, but before you use any Firebase services"_.
1. Add additional features, if needed; a [CDN link](https://firebase.google.com/docs/web/setup#expandable-8) will get you setup quickly. There are other options, such as [using Node to install](https://firebase.google.com/docs/web/setup#expandable-10) them.

## Command Line Steps

1. Install firebase-tools globally. `npm install -g firebase-tools`
1. Check firebase was installed. `firebase --version`
1. Login to your Firebase account. `firebase login`
1. You will be redirected to login to your Google account.
1. Logout of your Firebase account if needed. `firebase logout`
1. Initiate a Firebase project in your VSCode workspace. `firebase init`
1. You will have to answer a number of questions about your project. Enable specific options with the `space bar` or press `Enter` to accept defaults
1. Steps as of December 22.
    - _Which Firebase CLI features do you want to set up?_
        - I will choose "Hosting" and "Emulators".
    - _First, let's associate this project directory with a Firebase project_
        - I will choose "Use an existing project", since we already made a project.
        - Select the web app name that you created before.
    - _What do you want to use as your public directory?_
        - Press enter to accept the default: `public`.
    - _Configure as a single-page app?_
        - I will choose `y`.
    - _Set up automatic builds and deploys with GitHub?_
        - I will choose `y`.
    - _File `public/index.html` already exists. Overwrite?_
        - I will choose `n`.
    - _For which GitHub repository would you like to set up a GitHub workflow?_
        - Enter your GitHub repo in username/repo-name format: `yourUsername/js-babel-firebase`
    - _Set up the workflow to run a build script before every deploy?_
        - Select Yes.
    - _What script should be run before every deploy?_
        - Press `Enter` to select the default: `npm ci && npm run build`
    - _Set up automatic deployment to your site's live channel when a PR is merged?_
        - Press `Enter`. You can always delete the workflow later from the `.github` folder.
    - _What is the name of the GitHub branch associated with your site's live channel?_
        - `main` is the default.
    - _Which Firebase emulators...?_
        - I will only choose "Hosting Emulator" with the space bar, then press `Enter`.
    - For the next 4 questions, press `Enter` to accept the defaults.
1. This setup will generate new files in your repository: `firebase.json` and `.firebaserc`. It will also generate two YAML files under the `.github` folders.
1. If you are using emulators for hosting, then you can start the preview with `firebase emulators:start`
1. Alternatively, you can use the `firebase serve` command.
1. Deploy your app to Firebase. `firebase deploy`

## Easy Continuous Integration with Firebase

During the `firebase init` session, you will have the option to choose whether you want to auto-deploy on merge to the main branch and/or on pull request. If you've never tried CI, then this is an opportunity to get your feet wet with CI!

This initiation step will setup two workflow documents in a `.github` folder, which are in YAML format.

You can specify build steps which run automatically with a GitHub Action; this is a great time to auto-compile your ES6.

Here is an example of how this document will look. Please take note of the default `run` step: **`npm ci && npm run build`**, which first installs node_modules, then runs the build command specified in the `package.json` file.

```yaml
jobs:
    build_and_preview:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v2
            - run: npm ci && npm run build
            - uses: FirebaseExtended/action-hosting-deploy@v0
              with:
                  repoToken: "${{ secrets.GITHUB_TOKEN }}"
                  firebaseServiceAccount: "${{ secrets.FIREBASE_SERVICE_ACCOUNT_APP_NAME }}"
                  projectId: app-name
              env:
                  FIREBASE_CLI_PREVIEWS: hostingchannels
```

Note about `npm ci` vs `npm i`:

> This command is similar to npm install, except it's meant to be used in automated environments such as test platforms

Source: [npmjs.com](https://docs.npmjs.com/cli/v6/commands/npm-ci#description)

If you also need to build LESS or SASS, you can install the dependencies, then add them to your `build` command in `package.json`.

### Additional Links

- Home page for the [official Firebase documentation](https://firebase.google.com/docs/)
- [Firebase web setup documentation](https://firebase.google.com/docs/web/setup)