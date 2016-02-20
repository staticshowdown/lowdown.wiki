**Please follow the instructions in this guide carefully!**

### The Basics

1. Install the Firebase CLI: `npm install -g firebase-tools`
2. Login to the Firebase CLI: `firebase login`
3. Ensure you can see `ss16-<your-team>` when you run `firebase list`
4. Install the Travis CI CLI: `gem install travis`
5. Login to the Travis CI CLI: `travis login --pro`

### Setting Up Your Project Directory

Create a directory for your project. If you'd like, you can start by cloning a seed application such as:

* [Angular 2 Seed App](https://github.com/jeffbcross/angularfire2-seed)
* [Polymer Starter Kit](https://github.com/polymerelements/polymer-starter-kit/)

Once you've created the directory, enter it and run `firebase init`. Pick your Static Showdown app and specify a `public` directory appropriate for your chosen framework and toolset.

### Adding Travis

We **strongly encourage** you use Travis CI to automatically deploy your app on commits. This ensures you won't run into last-minute deploy issues. Create a `.travis.yml` and add this to it:

```yaml
language: node_js
sudo: false
script: npm run build
cache:
  directories:
  - node_modules
deploy:
  provider: firebase
  skip_cleanup: true
```

Next, run `travis encrypt --add deploy.token -- $(firebase prefs:token)` which will store an encrypted deploy token in the YML file for authentication.

Now you just need to add a "build" script to your `package.json`. For instance, if I have a gulp app it might look like:

```json
{
  "scripts": {
    "build": "gulp"
  }
}
```

Alternatively you can alter the `script` in your `.travis.yml`

### Good to Go!

Now any time you push to master, Travis will auto-deploy to your team's official entry site. Go forth and hack with confidence!