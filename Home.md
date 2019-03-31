# Welcome to the CAPIv2-Updater wiki!

Table of Contents
=================

- [Configure](#configure)
  * [Script settings](#script-settings)
  * [EDSM settings](#edsm-settings)
  * [Canonn APIv2 settings](#canonn-apiv2-settings)
- [Commands](#commands)
  * [Build](#build)
  * [Run without building](#run-without-building)
  * [Status](#status)
  * [EDSM Data](#edsm-data)
    + [Systems](#systems)
    + [Bodies](#bodies)
  * [Reports](#reports)
  * [CMDR Kills](#cmdr-kills)
___

# Configure

You can view a basic default settings file [here](https://github.com/canonn-science/CAPIv2-Updater/blob/master/src/settings.js), and read below to see what each of the settings does as well as any warnings on changing them.

## Script settings

`LOCALE` is used to define the default language, this by default is `en-US`

`TIMEZONE` is used for reporting and local output in your timezone. ( See the [following](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString) Mozilla knowledge article for more information )

## EDSM settings

`API_EDSM_URL` is the EDSM API URL to use when asking for updated system and body data

`EDSM_DELAY` is the delay in ms between calls to the EDSM API to prevent hitting the rate limit

`EDSM_MAX_CALL_STACK` is used to define how many systems to ask EDSM for per systems call

`ERR429_DELAY` is the timeout in ms if you hit the EDSM rate limit (HTTP Code 429)

## Canonn APIv2 settings

# Commands

## Build

## Run without building

## Status

## EDSM Data

### Systems

### Bodies

## Reports

## CMDR Kills