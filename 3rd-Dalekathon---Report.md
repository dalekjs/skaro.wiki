The third Dalekathon™ is over. We spent 5 days in Hamburg (Germany) and got a couple of things done. 

The next (fourth) Dalekathon™ is planned for June 4th - 7th. It is going to take place in Cologne (Germany) or remote (virtual office via Google Hangouts).

---

To get started you need to clone and install Skaro

```sh
git clone https://github.com/dalekjs/skaro.git
cd skaro
npm install
```

---

To start working with real WebDriver instances we created [dalek-driver-phantomjs](https://github.com/dalekjs/dalek-driver-phantomjs) and [dalek-driver-chrome](https://github.com/dalekjs/dalek-driver-chrome). We also settled on [dalek-driver](https://github.com/dalekjs/dalek-driver) to be the package we want generic driver and WebDriver tests to reside in. We figured out [how to handle WebDriver in Dalek](https://github.com/dalekjs/skaro/wiki/How-Dalek-Uses-WebDriver).

We decided to create a generic WebDriver test suite to verify a driver's compliance with the spec. The results of that suite are supposed to help us identify holes in the browser/driver implementation that we may be able to fix in a facade from within the driver. The results are persisted per driver so we can later transform them into support tables and integrate them in Dalek plugin docs (driver support table -> WebDriver method -> WD.js method -> Dalek plugin).

We realized that drivers shows different behaviors while still being specification compliant. We'll create another suite of tests to identify these issues (we call that ["capability map"](https://github.com/dalekjs/dalek-driver#capabilitites)) per driver. The capability map can be used by Dalek plugins to achieve a consistent behavior. We consider it important to provide the Dalek *user* with a consistent API - one where the user does not have to know about differences between Chrome and Firefox and Phantom unless absolutely necessary.

We started working on "contribution relevant things" like linting, automated tests and builds (using TravisCI) etc. in the [dalek-driver-phantomjs](https://github.com/dalekjs/dalek-driver-phantomjs) package.

We cleaned up the Skaro Readme and transformed the various notes into [issues](https://github.com/dalekjs/skaro/issues) that are tagged and put on a roadmap (which isn't fixed). There are currently about 90 TODOs in the code that still need to be evaluated and transformed to issues. We decided to try out [waffle.io](https://waffle.io/dalekjs/skaro) to figure out what we're working on (on top of github issues).

---

We have implemented a couple of plugins to have a basis for testing the driver, registry, runner orchestration ([wd-test.js](https://github.com/dalekjs/skaro/blob/master/example/tests/wd-test.js)). The full dalek pipeline can be engaged by running either of the following commands:

```sh
bin/dalek.cli.js run --config=example/browser-config.json --browser phantomjs
bin/dalek.cli.js run --config=example/browser-config.json --browser chrome
```

The plugins we implemented are

* [browser.open](https://github.com/dalekjs/skaro/blob/master/src/plugins/browser/browser.open.js) - non element action
* [action.click](https://github.com/dalekjs/skaro/blob/master/src/plugins/action/action.click.js) - single element action (native wd)
* [action.value](https://github.com/dalekjs/skaro/blob/master/src/plugins/action/action.value.js) - multi element action (wd.execute backed)
* [assert.attribute](https://github.com/dalekjs/skaro/blob/master/src/plugins/assert/assert.attribute.js) multi element expectation assertion
* [assert.selected](https://github.com/dalekjs/skaro/blob/master/src/plugins/assert/assert.selected.js) - multi element boolean assertion
* [assert.url](https://github.com/dalekjs/skaro/blob/master/src/plugins/assert/assert.url.js) - non element expectation assertion
* [assert.value](https://github.com/dalekjs/skaro/blob/master/src/plugins/assert/assert.value.js) - mutli element expectation assertion
* [is.equal](https://github.com/dalekjs/skaro/blob/master/src/plugins/is/is.equal.js) - invertable expectation

There is currently one example test for plugins: [browser.open.test.js](https://github.com/dalekjs/skaro/blob/master/test/plugins/browser/browser.open.test.js). A phantomjs instance and an internal webserver (serving [test/resources/web](https://github.com/dalekjs/skaro/tree/master/test/resources/web)) is made available to plugin tests.

We are considering splitting the `src/plugins` and `test/plugins` into a separate package `dalek-plugin-core`. We're also thinking about [simplifying the plugin API](https://github.com/dalekjs/skaro/issues/31) in a way that removes most of the (repeating) boilerplate code.

Tests can be run through gulp: `gulp test`

---

We decided that no package (skaro, dalek-driver-*, etc) will have its own documentation, but rather provide the necessary information in a standardized form. A "cronjob" will scour npm for packages with the appropriate tags and assemble the raw docs in the [dalek-docs](https://github.com/dalekjs/dalek-docs/) package. Another "cronjob" will generate HTML from the information collected in the raw docs package. This should allow us to

1. provide the docs for third party plugins right on dalek.com (aiding discovery, hopefully mitigating name conflicts)
2. investigate how local plugins (i.e. not published to npm) and the raw docs can be used to create project specific docs for the testing framework - we expect many plugins will be written, and want to make it *simple* for QA and devs to figure out their testing infrastructure.

---

There's still a *lot* to be done. We're trying to this stuff in the open whenever possible, so anyone can chime in. You are very welcome to join us down the rabbit hole. We can make use pretty much any expertise: designer for page+docs, Q&A person to verify our API is what they want, programmers to fill the gaps, DevOps to help with everything else. If you're interested in Dalek and working with us towards these - admittedly huge - goals, drop a line in the [contributing](https://github.com/dalekjs/skaro/issues/1) issue to get updates. That said, there are still things to do before a proper [0.1.1](https://github.com/dalekjs/skaro/milestones/0.1.1%20-%20Plugins) (the alpha allowing for contributions) can be shipped.

@asciidisco will be focusing on the driver and WebDriver side of the code as well as lead the "build tools" charge. @rodneyrehm is covering the Skaro side (runner, plugins, …) and looking into the API documentation. (In case that's relevant)
