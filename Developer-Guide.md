### Dependencies

The development version works a little differently than the production version. The GitHub repo is "raw": the plugin dependencies aren't present.

In order to work with the development branch you will need the following on your development environment:

- [Composer](https://getcomposer.org): *If you're not familiar with Composer you should have a look at the [quick start guide](https://getcomposer.org/doc/00-intro.md).*
- [Node.js](http://nodejs.org/): *You simply need to install NodeJS for your platform. You will need it to use npm, the Node.js package manager.*
- [Grunt](http://gruntjs.com/getting-started): *We use grunt to automate front-end stuff. Install it with `npm install -g grunt-cli`*

### Getting Started

Don't sweat it! It's no big deal. Dependencies are managed by Composer. Once you downloaded the `master` branch, there is only one thing you need to do: open the terminal at the plugin's location and type

```
composer install
```

This command will do a few things for you:

1. Install the plugin dependencies (via Composer)
2. Install Grunt & all Grunt modules (via `npm install`)
3. You should now be able to launch the default Grunt task with `grunt`