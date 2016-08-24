# Plan
Plusieurs branches, une pour chaque type de test.

# Results

## PHPUnit + browser emulator (wrapper for HTTP request + HTML parser, not a real browser)
### Pros
- fast runtime
- high level functions to browse, click, fill the forms and make assertion about the page
  Simpler and faster to write than manual requests + HTML parsing (that was horrible)

### Cons
- Most features are a bit hard to test because of heavy use of Ajax
e.g. seeing the lists/indexes. Because we have to see the source code or use the browser network tool to know which url and which parms allow to see stuff.
- Still horrible: Many features are **extremely hard** to test
  - forms: almost all are triggered by Ajax to perform some validation
    - e.g. with resources it's not possible to use the browser network tool to easily capture the params due to the manual redirection made by the JS.
       So the other way is to inspect the JS and HTML to find what will be the request. Something went wrong and I managed to create a resource without any data and it's page is empty and the not even the delete button show up...
    - A lot of time(one have to always take into account what is Ajax and what is not)
    - Not very reliable results because on can forget to add params in forms that the front end actually enforces → can do things impossible in the really and break Coral.
    - The test don't really show what a user it doing as there are steps to compensate the lack of JS everywhere. (raw requests, requests to Ajax content)
- Impossible to test many things
    - It can't be useful to cover the views enough to refactor/separate them from the logic.
- no AJAX, so we have to use the AJAX requests URLs directly
  Cost in time to pay attention of was is AJAX and what is not.
  Can't just navigate as if one was on a real browser, so it takes more steps to see the data we want.
- HTML not the same because a real browser fix it.
  Thus it may(e.g. happens with tables) will add tags (e.g. tbody) and CSS selectors that work on a real browser might not in the emulator.


## PHPUnit + real browser (PhantomJS, headless, no GUI but very accurate page rendering, because it uses webkit)
### Pros
#### Same behavior as the real app
Like for a real real user, same HTML, Ajax works
#### Can basically test anything
Even bugs like https://github.com/Coral-erm/Coral/issues/73
Because if the HTML is broken enough so that the error message is not visible, the test will fail.
While a browser emulator will find the text of the error message and consider that it's here.
#### Allows for a decent code coverage
Compared to a browse emulator which will missing many server side code if one doesn't does many Ajax calls manually.
### Cons
- Ajax can be a bit hard to handle (wait for content or form to have loaded) but the custom helper functions to deal with that are already written.
  ~~So it's just paying attention to what is made with Ajax and needs some precautions~~
  There are still some edge cases that will cause random failures.

#### Slow runtime
Having dozens of test will take several minutes to run

#### Doesn't automatically wait for page having reloaded
For changing the language it took some time to make work required some ugly (and potentially unreliable) sleep.
Codeception handled that seamlessly.

## Codeception + real browser (PhantomJS)
### Pros
#### Wait automatically for many case where one would the page+Ajax to finish loading
#### One can easily define helpers for all tests.
Helpers are just function to help doing some task.
For tests it would be for example combining things that often come together.
For example, waiting for the Ajax to finish before filling a form.
#### when a tests fails, automatically takes a screenshot and keeps the HTML source code in the page

#### Handles without issue our strange menu links
Browsers dev tools show that the link itself doesn't have an area.
That's why it's not directly clickable with Mink and one must use click on the inner div.
Hopefully "only" the links of the menus are like this.

#### Less prone to randomly failing tests (flaky tests)
The final version of the test has been ran more than 3100 times without issues.
It's usually a bit hard avoid having flaky tests but it seems that Codeception manages to handle for us most of the case where one would have to do a specific check like `waitForText` or `waitForElement`.

### Cons
#### Slow runtime
Having dozens of test will take several minutes to run

# Instructions
## Just once for all branches
### Download composer if you don't already have it
`wget -O bin/composer https://getcomposer.org/download/1.2.0/composer.phar && chmod +x bin/composer`
### Enable the bz2 extension (used to extract PhantomJS)
`extension=bz2.so` on Linux

## Codeception + PhantomJS
### Install
`bin/composer install`
### Usage
#### 1. Launch PhantomJS in a terminal
`bin/phantomjs --webdriver=4444`
#### 2. Run the test suite (provide the url and credentials for your local Coral instance)
`BASE_URL=http://localhost/coral/ CORAL_LOGIN=my_login CORAL_PASS="my passphrase" bin/codecept run -vv`

## PHPUnit + browser emulator
### Install
`bin/composer install`
### Usage (provide the url and credentials for your local Coral instance)
`BASE_URL=http://localhost/coral/ CORAL_LOGIN=my_login CORAL_PASS="my passphrase" bin/phpunit tests --colors=auto`

## PHPUnit + real browser
### Install
`bin/composer install`
### Usage
#### 1. Launch PhantomJS in a terminal
`bin/phantomjs vendor/jcalderonzumba/gastonjs/src/Client/main.js 8510 1280 900`
#### 2. Run the test suite (provide the url and credentials for your local Coral instance)
`BASE_URL=http://localhost/coral/ CORAL_LOGIN=my_login CORAL_PASS="my passphrase" bin/phpunit tests --colors=auto`

# Misc stuff
## Why not just HTTP requests tests ?
I tried lower level tests:
- but the server responds HTML even in AJAX requests so I need to parse HTML to check the response and the most efficient tools (and easier to use by the other devs with low testing XP) are the GUI test tools
- lower level tests don't cover the JS which contains a decent part of the logic (and most user input validation, yes, client side T_T)
- they don't cover that the HTML is not totally broken. A lot of refactoring is needed to separate the logic and the view (hundred lines multiple php files that output part by part the page) so regressions on that side will be expected.
- the aim is to automate the manual checking (installer, critical workflows) that is systematically done and consuming our low QA resources (delaying releases and pull request merges)