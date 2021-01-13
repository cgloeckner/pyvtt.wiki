# Developers Documentation

## Software in Use

This software written in Python3 (mainly with 3.8.5) and is designed to be run on Linux-based system (main target is Linux Ubuntu, mostly developed and tested on Ubuntu 20.04 LTS). It serves as a HTTP(S) WSGI-based webserver using bottle and gevent. The database is driven by pony and several SQLite databases.

## Software Architecture

The VTT is driven by an instance of the `Engine` class, which holds various subsystems:
* Logging API based on python's `logging` module
* Paths API for abstracting all paths referring to the local harddrive
* an API for creating "fancy" (random) URLs
* Settings API for loading JSON-based VTT-configurations
* Patreon-Auth-API based on Patreon's OAuth API
* E-Mail-Notification for unhandled exceptions based on python's `smtplib` module

The Client is driven by jQuery and runs party on WebSockets.