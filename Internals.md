
This page contains information on internals of Gsb4j. Basically, Gsb4j is build up using well-known components like Guice, SQLite, Jetty, and others.

Currently, this page is by no means complete and comprehensive, and hopefully will be updated as needed.

## Guice
Yeah, Guice dependency injection framework is like skeleton of Gsb4j. Everything in Gsb4j is wired up by Guice and bootstrapping Gsb4j is nothing different than bootstrapping Guice modules in the project.

## SQLite
SQLite is number one embedded SQL database engine. Ok, don't argue my saying of "number one", just read it as "one of the best". Due to its embedded nature, you can run Gsb4j without you setting up a local database because SQLite is embedded into Gsb4j. SQLite has tables for each threat description as specified by API docs. Upon receiving new threat list updates from Google Safe Browsing API, Gsb4j applies updates to local data and persists data using SQLite.

So how Gsb4j speaks to SQLite? Of course JDBC! Gsb4j uses [this SQLite JDBC Driver](https://github.com/xerial/sqlite-jdbc).

## Jetty
Jetty is used in HTTP proxy module for Gsb4j.

