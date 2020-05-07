This is a consolidation of the information you'll need when contributing the open source oneleif website.

***

## Table of Contents
* [Environments](#environments)
* [Standards/Guidelines](#standardsguidelines)
* [Tools](#tools)
* [Brainstorming](#brainstorming)

***

# Environments

**Currently the oneleif website only has two environments:**

### Development
The development environment is reserved for testing and auditing our work before sending our work to production. The [develop-v1 branch](https://github.com/oneleif/olWebsite-React/tree/develop-v1) is currently our branch that deploys to our development environment;

which you can find here: https://dev.oneleif.com/

As you can see this environment is simply a sub-domain of our website, easy enough right? If you are doing work on version 1 of the oneleif website then point your branch at the develop-v1 branch. After it's merge wait a bit and you'll see it deployed to that environment.

### Production
The production environment is reserved for displaying the great work done by our developers and designers! The master branch is the branch that deploys to our production environment.

which you can find here: https://oneleif.com/

The production development is only pushed to in major and minor releases and important patches if there are any breaking bugs in the production website

***

# Standards/Guidelines

As a front end open source team we got together and discussed the desired guidelines for how our code should look and how we should be implementing our code.  

Any of the standards can be brought up and reevaluated once you've submitted a proposal; you can find the steps to do that [here](https://github.com/oneleif/olWebsite-React/wiki/How-to-Propose-Coding-Standard).
* [Git standards](https://github.com/oneleif/olWebsite-React/wiki/Git-Standards)
* [Front End Code Standards](https://github.com/oneleif/olWebsite-React/wiki/Front-End-Code-Standards)
* [CSS Styling Guide](https://github.com/oneleif/olWebsite-React/wiki/CSS-Styling-Guidelines)
* [Front End Test Guide](https://github.com/oneleif/olWebsite-React/wiki/Front-End-Test-Guidelines)

***

# Tools

Tools that are used directly by our website, which is a generated CRA (Create React App), can be viewed in our projects [package.json](https://github.com/oneleif/olWebsite-React/blob/develop/package.json)
* React modules: 
    * React-router, react-router-dom
       * https://reacttraining.com/react-router/web/guides/quick-start
    * react-icons
       * https://react-icons.netlify.com/#/
* CSS Preprocessor: Sass
    * https://sass-lang.com/
* Linting: Es-lint, prettier
    * https://eslint.org/
* Husky
    * https://github.com/typicode/husky
* Continuous Integration: Circle CI
    * https://circleci.com/
    * [![CircleCI](https://circleci.com/gh/oneleif/olWebsite-React.svg?style=svg)](https://app.circleci.com/pipelines/github/oneleif/olWebsite-React)
* Icons:  FontAwesome

Feel free to make a proposal for new or better tools; you can find the steps to do that [here](https://github.com/oneleif/olWebsite-React/wiki/How-to-Propose-Project-Tool).

***

# Brainstorming

If you want to throw some ideas in or get an idea of some features we're working toward, feel free to check out our [brainstorming notes](https://github.com/oneleif/olWebsite/wiki/Website-Ideas-Brainstorming)