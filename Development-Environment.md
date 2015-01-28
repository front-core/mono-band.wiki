You first need to install [Node.js](http://nodejs.org/).

## Install Node (by ndenv)

1. Install ndenv (https://github.com/riywo/ndenv#install)
2. Install node-build (https://github.com/riywo/node-build#install)
3. Install node (version of described in `.node-version`)

```sh
$ ndenv install
$ ndenv rehash # Rehash
```

## Install Node modules

### Global node modules

#### Grunt CLI

```sh
$ npm install -g grunt-cli
$ ndenv rehash # Rehash
```

#### Bower 

```sh
$ npm install -g bower
$ ndenv rehash # Rehash
```

### Local node modules

Install node modules described in `package.json`.

```sh
$ npm install
```

## Install Bower packages

Install bower packages described in `bower.json`.

```sh
$ bower install
```


## Grunt tasks

### Serve

Launch preview server.

```sh
$ grunt serve
```

### Build

Build for deploy.

```sh
$ grunt build
```

Launch preview server for build version.

```sh
$ grunt serve:dist
```