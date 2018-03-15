## Overview

Cockpit currently defaults to self-signed certificates, with no obvious way to change this. The user experience, especially for first-time use, should be improved.

## Problem description

Invalid (including self-signed) certificates can be worked-around in many browsers (Firefox and Chrome), but not all (Safari, including iOS). Even in the best case scenario, where it's possible to accept invalid certificates, browsers show a bunch of scary warning language and usually show odd interface choices.

## Goal

Make it easy to use a valid certificate in Cockpit.

## Blocking

Bad certificates stop the following:
- iPhone & iPad usage
- Ease of use for common desktop browsers
- Future browsers which may stop accepting invalid certificates as a workaround (Firefox and Chrome both have been tightening down TLS)
  - It's not a big leap from policies outlined in official blog posts like [Moving towards a more secure web](https://security.googleblog.com/2016/09/moving-towards-more-secure-web.html) and [Secure Contexts Everywhere](https://blog.mozilla.org/security/2018/01/15/secure-contexts-everywhere/) to blocking features Cockpit depends on when an invalid certificate is used
- Good security practices

## Stories

TBD

## Solutions

- Better documentation
  - The website should have a quick start page, linked and/or included from [the running page](http://cockpit-project.org/running.html).
  - Cockpit itself should treat the certificate issue as a problem and prominently include messaging to this effect, as well as a way to fix the problem.
- Command line helper command to fix certificate issues (by running letsencrypt or installing a certificate)
- Cockpit-based UI to add certificates (letsencrypt / upload) ­— used in a browser where a self-signed cert has been accepted