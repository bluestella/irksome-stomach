# irksome-stomach: Project Overview

## What it is

`irksome-stomach` is a small single-page web app (AngularJS 1.x) generated with the Yeoman `generator-angular` scaffold (v0.12.1, Oct 2015). It is, at present, **unmodified scaffold output**. It has no business logic, no backend, no data model and no custom features. The only addition after the initial scaffold is a Karma test config (commit "added some karma").

What a visitor sees today:

- `/#/` renders the Yeoman "'Allo, 'Allo!" jumbotron plus three marketing blurbs (HTML5 Boilerplate, Angular, Karma).
- `/#/about` renders the text "This is the about view."
- Any other route redirects to `/#/`.

Treat the repo as a starting point for an Angular app, not a finished product. The name "irksome-stomach" suggests a topic, but nothing in the code implements one.

## Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Framework | AngularJS `^1.3.0` | Module `irksomeStomachApp`. Controllers use `controllerAs`. |
| Angular modules | ngAnimate, ngAria, ngCookies, ngMessages, ngResource, ngRoute, ngSanitize, ngTouch | All loaded, but only ngRoute is actually used. |
| Routing | `ngRoute`, hash-based (`#/`, `#/about`) | Defined in `app/scripts/app.js`. |
| UI | Bootstrap `^3.2.0` (CSS and JS) plus jQuery | Custom styles in `app/styles/main.css` (Yeoman jumbotron/marketing layout). |
| Package management | Bower (front-end libs), npm (build tooling) | `bower.json`, `package.json`, `.bowerrc` (installs to `bower_components/`). |
| Build/task runner | Grunt `^0.4.5` | Uses jit-grunt, usemin, filerev, uglify, cssmin, htmlmin, imagemin, ngAnnotate, autoprefixer, wiredep, livereload. |
| Unit tests | Karma + Jasmine, PhantomJS | `test/karma.conf.js`, specs in `test/spec/controllers/`. |
| Linting | JSHint | `.jshintrc`, `test/.jshintrc`. |
| CI | Travis CI | `.travis.yml` targets Node `iojs`, `0.12`, `0.10`. |
| Analytics | Google Analytics snippet in `app/index.html` | Placeholder ID `UA-XXXXX-X`. |

The toolchain is from 2015 and is end-of-life. AngularJS, Bower, Grunt 0.4, PhantomJS and Node 0.10/0.12 are all unmaintained, so expect friction installing and running on a current machine.

## Repository layout

```
.
├── app/                     # The web app (served as-is in dev; built into dist/ for release)
│   ├── index.html           # Shell page: loads vendor + app scripts, hosts <ng-view>
│   ├── scripts/
│   │   ├── app.js           # Module definition and route config
│   │   └── controllers/
│   │       ├── main.js      # MainCtrl  (exposes a 3-item awesomeThings list)
│   │       └── about.js     # AboutCtrl (same list)
│   ├── views/
│   │   ├── main.html        # Home: Yeoman jumbotron + marketing blurbs
│   │   └── about.html       # "This is the about view."
│   ├── styles/main.css
│   ├── images/yeoman.png
│   └── 404.html, robots.txt, .htaccess, favicon.ico
├── test/
│   ├── karma.conf.js        # Karma config (Jasmine, PhantomJS)
│   └── spec/controllers/    # One spec per controller
├── Gruntfile.js             # Build, serve and test pipeline
├── bower.json               # Front-end dependencies, app name/path
├── package.json             # Build/test tooling (devDependencies only)
└── .editorconfig, .jshintrc, .travis.yml, .yo-rc.json, .gitignore
```

Notes:

- Neither controller does anything yet. `MainCtrl` and `AboutCtrl` each expose a hard-coded `awesomeThings` array. The views never render it.
- `.DS_Store` files are committed (macOS artifacts) and could be removed.

## How it works at runtime

1. The browser loads `app/index.html`, which pulls in jQuery, Angular, Bootstrap and the Angular add-on modules from `bower_components/`, then `scripts/app.js` and the controllers.
2. `app.js` registers the `irksomeStomachApp` module and configures `$routeProvider`.
3. `ngRoute` swaps the matching template (`views/main.html` or `views/about.html`) into the page and binds its controller as `main` or `about`.

There is no server-side code or API, and the app makes no network calls.

## Common commands

Prerequisites: Node and npm, plus global `grunt-cli` and `bower`. An old Node version (about 0.10 to 4) is likely needed for the toolchain to install cleanly.

```bash
npm install && bower install   # install tooling and front-end libs
grunt serve                    # dev server with livereload
grunt test                     # run Karma unit tests (PhantomJS)
grunt build                    # produce minified, revisioned dist/
grunt                          # default: jshint + test + build
```

`npm test` is an alias for `grunt test`.

## Testing

Two Jasmine specs, one per controller. Each asserts that `awesomeThings` has 3 items. They cover only the placeholder scaffold. There are no route, view or end-to-end tests.

## Status and caveats

- **Scaffold only.** Real functionality has not been built yet.
- **Dated dependencies.** The Angular `^1.x` range resolves to the final AngularJS release. The toolchain is unmaintained, and the README, `.travis.yml` and engine constraints all reflect 2015-era Node.
- **Analytics placeholder.** The GA snippet uses a dummy ID and the legacy `analytics.js`. Remove or configure it before shipping.
- **Unused Angular modules.** Most of the eight loaded Angular modules are unused and can be pruned to shrink the bundle.
- **README is minimal.** It is the stock Yeoman text and does not describe the project's purpose.
