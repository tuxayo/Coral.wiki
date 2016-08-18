# Critères d'acceptation
- [ ] avoir creusé un peu pour essayer d'utiliser une DB de test séparée - 10:35 déjà passées
    - [ ] et la wiper à chaque lancement de la suite de tests
- [X] finir de refactor le test codeception
- [X] faire en sorte que tout les tests fassent exactement la même chose si possible. (checkent les mêmes elements du DOM) - 2h prévue
- [X] avoir fait un test avec chaque stack intéressante
- [X] avoir fait schéma de chaque stack
- [ ] rédiger des tips pour gérer l'Ajax 1h prévue
- [X] avoir rendu le setup aussi simple que possible pour chaque stack - 1h prévue
    - [X] inclure le binaire de composer
    - [X] installer phpunit par composer
- [ ] choper la base URL de Coral à partir d'une variable d’environnement - 1h prévue
- [X] instructions de setup et de test pour chaque stack - 1h prévue
- [ ] rédiger la méga issue
    - [ ] en se basant sur le pad https://public.etherpad-mozilla.org/p/coral-automated-tests
    - [ ] en intégrant ce qu'il y a ici
(petites tâches: 6h planned - 2h35 for now)
# Plan
Plusieurs branches, une pour chaque type de test.

## quoi tester?
Trouver un truc en rapport avec **merge les DBs** ou **merge des classes dupliquées** entre modules. Mais c'est des trucs qui impactent tout donc ça oblige à avoir déjà une couverture assez complète. Ou alors un truc en rapport avec **extraire de la vue dans un fichier à part.**
Parce concrètement c'est pour ces trucs là que j'ai besoin de tests.

Il aussi faudrait trouver une user story intestable sans test GUI.

## Choosen
Créer une ressource, la voir dans la liste et la supprimer pour avoir un test complet (et indépendant des données existantes)

## Tools/techniques considered
### BDD syntax (Gherkin)
Doable with Codeception and Behat.
If we don't have non coders writing tests, then it might not be that useful.
Except if the other devs especially like the principle but it's more likely that this will be just another layer of abstraction to learn without obvious benefits.

## Thing to try/consider
### will breaking the modals (by breaking thickbox) make a test fail?

### Kahlan (test framework)
Rspec syntax: more readable and sharing context are useful.
More important it can do monkey patching and allows us to test things without setting up dependency injection.
http://kahlan.readthedocs.io/en/latest/monkey-patching/
https://github.com/warrenseymour/kahlan-lightning-talk/blob/master/spec/demoSpec.php#L44
Note: it seem to work only with OO code, see if this is a problem in Coral code. But after all it can even mock the time() function.

### AspectMock
Monkey patching lib, allows to do it in other frameworks what Kahlan does
https://github.com/Codeception/AspectMock
Note: it seem to work only with OO code, see if this is a problem in Coral code. But after all it can even mock the time() function.

### PHPUnit-Mink integration
https://github.com/Shashi-ibuildings/PHPUnit-Mink

### Run built in server for each test
https://github.com/tiger-seo/PhpBuiltinServer

### Find a way to easily create data without doing dozens of click to setup each test
Like FactoryGirl and fixtures in Ruby+Rails.
Some lib exist but they are bound to an ORM.

# Ideas
## Utiliser une DB séparée pour les tests
- modifier le fichier de conf pour rajouter un prefix '_test' au nom de la DB
  ou modifier la classes Configuration
- créer les DB avec les même requêtes que à install
- truncate les table si elles y sont déjà
  comme ça on a pas de restes du précédent test échoué
- charger un dump SQL de la base clean (après install)

## être loggé sans devoir se logger
- voir le temps que ça prend vraiment de se logger si ça vaut le coup
- avoir cookie valide dans la base (apparemment côté serveur, ils n'expirent pas)
- set ce cookie

# Results

## PHPUnit + browser emulator (wrapper for HTTP request + HTML parser, not a real browser)
### Pros
- fast runtime
- easy setup (few dependencies)
### Cons
- Most features are a bit hard to test because of heavy use of Ajax
e.g. seeing the lists/indexes. Because we have to see the source code or use the browser network tool to know which url and which parms allow to see stuff.
- Many features are **extremely hard** to test
  - forms: almost all are triggered by Ajax to perform some validation
    - e.g. with resources it's not possible to use the browser network tool to easily capture the params due to the manual redirection made by the JS.
       So the other way is to inspect the JS and HTML to find what will be the request. Something went wrong and I managed to create a resource without any data and it's page is empty and the not even the delete button show up...
    - A lot of time(one have to always take into account what is Ajax and what is not)
    - Not very reliable results because on can forget to add params in forms that the front end actually enforces → can do things impossible in the really and break Coral.
    - The test don't really show what a user it doing as there are steps to compensate the lack of JS everywhere. (raw requests, requests to Ajax content)
- Impossible to test many things
    - It can't be useful to cover the views enough to refactor/separate them from the logic.

## PHPUnit + browser emulator (wrapper for HTTP request + HTML parser, not a real browser)
### Pros
- fast runtime
- high level functions to browse, click, fill the forms and make assertion about the page
  Simpler and faster to write than manual requests + HTML parsing.
- same code to use a real browser
### Cons
- no AJAX, so we have to use the AJAX requests URLs directly
  Cost in time to pay attention of was is AJAX and what is not.
  Can't just navigate as if one was on a real browser, so it takes more steps to see the data we want.
- HTML not the same because a real browser fix it.
  Thus it may(e.g. happens with tables) will add tags (e.g. tbody) and CSS selectors that work on a real browser might not in the emulator.

## PHPUnit + real browser (PhantomJS, headless, no GUI but very accurate page rendering, because it uses webkit)
### Pros
- Same behavior as with a real user, same HTML, Ajax works
- Can basically test anything, even bugs like https://github.com/Coral-erm/Coral/issues/73
  Because if the HTML is broken enough so that the error message is not visible, the test will fail.
  While a browser emulator will find the text of the error message and consider that it's here.
### Cons
- Ajax can be a bit hard to handle (wait for content or form to have loaded) but the custom helper functions to deal with that are already written.
  So it's just paying attention to what is Ajax and needs them.

## Codeception + real browser (PhantomJS)
#### Pros
##### One can easily define helpers for all tests.
Helpers are just function to help doing some task.
For tests it would be for example combining things that often come together.
For example, waiting for the Ajax to finish before filling a form.
TODO see also Actors and Page Objects
##### when a tests fails, automatically takes a screenshot and keeps the HTML source code in the page

### Cons
#### Slow runtime
Having dozens of test will take several minutes to run

# Instructions
## Just once for all branches
### Download composer if you don't already have it
`wget -O bin/composer https://getcomposer.org/download/1.2.0/composer.phar && chmod +x bin/composer`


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
some_awesome_person_on_IRC: I tried lower level tests:
- but the server responds HTML even in AJAX requests so I need to parse HTML to check the response and the most efficient tools (and easier to use by the other devs with low testing XP) are the GUI test tools
- lower level tests don't cover the JS which contains a decent part of the logic (and most user input validation, yes, client side T_T)
- they don't cover that the HTML is not totally broken. A lot of refactoring is needed to separate the logic and the view (hundred lines multiple php files that output part by part the page) so regressions on that side will be expected.
- the aim is to automate the manual checking (installer, critical workflows) that is systematically done and consuming our low QA resources (delaying releases and pull request merges)