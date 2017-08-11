# Integrates Facebook Pixel with Craft Commerce

## Overview

This is a plugin that provides default Facebook Pixel functionality for Craft Commerce (CraftCMS).

If you're wondering how to setup a Facebook Pixel follow this [guide](https://developers.facebook.com/docs/facebook-pixel/using-the-pixel).

We want fbpixel to be as hands off for it's user's as it can be. That being said, there is a bit of setup needed to make sure it works best for everyone.

## Quickstart and Tips

Make sure you have defined your fb pixel id (either in config or admin settings) and that you have placed `{% hook 'fbPixel.renderBase' %}` in your `layout.twig`.

We use [this tool](https://developers.facebook.com/docs/facebook-pixel/pixel-helper) to debug our facebook pixel.

If everything is working correctly, you'll see a couple events pop up on every page. Here's a screenshot of what a working facebook pixel looks like:

![fbpixel success](https://raw.githubusercontent.com/Moment-Inc/craft-fbpixel/master/resources/wiki/screenshots/fbpixel-success.png)

## Events

Here is the list of events that are currently supported:
* [ViewContent](https://github.com/Moment-Inc/craft-fbpixel/wiki/01.-ViewContent)
* [AddToCart](https://github.com/Moment-Inc/craft-fbpixel/wiki/02.-AddToCart)
* [InitiateCheckout](https://github.com/Moment-Inc/craft-fbpixel/wiki/03.-InitiateCheckout)
* [AddPaymentInfo](https://github.com/Moment-Inc/craft-fbpixel/wiki/04.-AddPaymentInfo)
* [Purchase](https://github.com/Moment-Inc/craft-fbpixel/wiki/05.-Purchase)
