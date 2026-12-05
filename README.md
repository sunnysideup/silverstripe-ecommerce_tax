# Silverstripe ecommerce tax module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_tax.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_tax)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_tax/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_tax/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_tax/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_tax?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/ecommerce_tax/version)](https://packagist.org/packages/sunnysideup/ecommerce_tax)
[![License](https://poser.pugx.org/sunnysideup/ecommerce_tax/license)](https://packagist.org/packages/sunnysideup/ecommerce_tax)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/ecommerce_tax/d/monthly)](https://packagist.org/packages/sunnysideup/ecommerce_tax)


## TL;DR

### GST Tax

What is it for?

Allows adding GST / VAT / any aother tax to an order

The concepts you need to know are:

* when the prices are inclusive, the site needs to have a default country, so that you know for which country the tax is added.
* in general, prices apply to all products, but using the GSTTaxDecorator you can make buyable (product) specific exceptions.
* you can add zero or more taxes through modeladmin.
* the taxes can either apply to one country or to all countries. In the future we may change this so they they can apply to more than one country (e.g. EU) or to specific regions (e.g. US state specific tax).
* you can either choose for the tax to apply to all buyables, or you can make it an "optional tax".
* when you have added the GSTTaxDecorator to the buyables you have two additional options: optional taxes can be added on a per-buyable basis and taxes that apply to all buyables can be removed from individual buyables.
* taxes also apply to all modifier charges except any GSTTaxModifiers.
* for both modifiers and buyables you can change the taxable amount by adding a method "portionWithoutTax" (this name of this method in is configurable)

### Developer

Nicolaas [at] sunnysideup.co.nz

### Documentation

Please contact author for more details.

Any bug reports and/or feature requests will be
looked at

We are also very happy to provide personalised support
for this module in exchange for a small donation.

### Requirements

see composer.json

### Project Home

See http://code.google.com/p/silverstripe-ecommerce

### Demo

See http://www.silverstripe-ecommerce.com

### Installation Instructions

1. Find out how to add modules to SS and add module as per usual.

2. Review configs and add entries to app/_config/config.yml
(or similar) as necessary.
In the _config/ folder of this module
you can usually find some examples of config options (if any).

### Outstanding issues (Silverstripe 6 review)

- composer.json: `sunnysideup/ecommerce` (old constraint `^5.0-dev`) has no Silverstripe 6 compatible release; the module extends its classes and cannot work without it - major.
- _dev/Zip2Tax.php: legacy `mysql_*` code with interpolated SQL; excluded from manifest, not used - minor.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/ecommerce_tax
```

### Configuration



In the `_config` folder you will find the `ecommerce_tax.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `ecommerce_tax.yml.example` files into your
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
