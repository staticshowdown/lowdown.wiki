Hosting for the Showdown is provided on Divshot's front-end app platform. It provides you with:

* Development, staging, and production [environments](http://docs.divshot.io/guides/builds) for your applications
* Zero-configuration global CDN acceleration for the production environment with [cache control](http://docs.divshot.io/guides/performance)
* Simple command-line interface that works great with existing tools
* Pretty URLs with [full custom routing](http://docs.divshot.io/guides/routing) for HTML5 pushState support

!!! **You will not find your app in Divshot Dashboard, only when using divshot-cli: `divshot apps`** !!!

[Beginners tutorial by @leoj3n](https://gist.github.com/leoj3n/1032940c7fcc78c0e290)

## Getting Started

You will be able to log in to your Divshot hosting account using your GitHub credentials.

1. Install the Divshot CLI: first [install Node.js/NPM](http://nodejs.org/download/) and then `npm install -g divshot-cli` (If you already have NPM installed, please update to the latest version)
2. Generate a sign-in URL: `divshot login`
3. Your browser will automatically open and complete login in the terminal.
4. CD to your local app folder
5. `divshot init`: For app name - use `ss15-TEAMNAME`, when asked if you want to create the app, choose **N**.
6. During `divshot init` It will ask for your app directory: This is the output of your build process should you have one (app/dist/public/_site). If you are not using a build process or your site is `root`, leave this blank.
7. If you have issues with the login process: [Chat on Gitter](https://gitter.im/staticshowdown/backchannel)

Once you've logged in, you will be able to create and deploy static web apps to Divshot with ease. Just check the [getting started documentation](http://docs.divshot.com/guides/getting-started) to get your feet wet.

We encourage you to try out the service ahead of the competition so that you feel familiar. If you have any questions, don't hesitate to reach out to the organizers (see [[Home]] for contact details).

## Deploying

Deploying is easy with Divshot

1. `YOUR BUILD PROCESS HERE` (Grunt/Gulp/Jekyll/Brunch/Etc)
2. `divshot push` (for Development)
3. `divshot push staging/production` (For Staging OR Production)
4. `divshot promote environment1 environment2` (e.g. from staging to production)

Example:

`jekyll build && divshot push staging`

**URLs**

Development: `development.ss15-TEAMNAME.divshot.io`

Staging: `staging.ss15-TEAMNAME.divshot.io`

Production: `ss15-TEAMNAME.divshot.io`

## Localhost Server

Divshot offers a localhost server that defaults to Port 3474.

To utilize this, use a build tool with a watch process such as Grunt.

In one Terminal Tab:

`grunt watch`

In another Terminal Tab:

`divshot server`

Your site will be available at `localhost:3474`

## Official Competition App

Your team will have an official competition application that will be created at or near the time of the competition start. It will have a name like `ss15-teamname`. All members of your team will be able to deploy to this application once the competition begins. You **must not deploy to this application before the competition begins**.

Once the competition begins, we encourage you to start deploying as soon as possible. Note that **after the competition ends you must not push new code to the production environment until judging is complete**. You can feel free to deploy to development or staging, but the judges will be evaluating the production environment.