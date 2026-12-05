# Silverstripe ecommerce delivery module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_delivery.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_delivery)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_delivery/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_delivery/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_delivery/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_delivery?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/ecommerce_delivery/version)](https://packagist.org/packages/sunnysideup/ecommerce_delivery)
[![License](https://poser.pugx.org/sunnysideup/ecommerce_delivery/license)](https://packagist.org/packages/sunnysideup/ecommerce_delivery)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/ecommerce_delivery/d/monthly)](https://packagist.org/packages/sunnysideup/ecommerce_delivery)


## TL;DR

Adds delivery options to your e-commerce installation.

### Developers

Nicolaas Francken [at] sunnysideup.co.nz

### Requirements

see composer.json file

### Project Home

See http://code.google.com/p/silverstripe-ecommerce

### Demo

See http://www.silverstripe-ecommerce.com

### Installation Instructions

 #. Find out how to add modules to SS and add module as per usual.
 #. Review configs and add entries to mysite/_config/config.yml (or similar) as necessary. In the _config/ folder of this module you can usually find some examples of config options (if any).

3. add to your `app/_config/ecommerce.yml`

```yml
Order:
  modifiers:
    - PickUpOrDeliveryModifier
```

Edit your database under admin/shop as you see fit (`http://app.co.nz/admin/shop/PickUpOrDeliveryModifierOptions`)

If you just want one or two things from this module
then of course you are free to copy them to your
app folder and delete the rest of this module.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/ecommerce_delivery
```

### Configuration



In the `_config` folder you will find the `ecommerce_delivery.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `ecommerce_delivery.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
