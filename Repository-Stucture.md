# Overview
We are using Organizations with submodules.

This means we have 4 different repositories:
* Minitwit
* Minitwit.Frontend
* Minitwit.Backend
* Minitwit.Storage

## Minitwit
This repository is the submodule root repository.
```sh
$ git submodule update
```
The above command will pull the linked submodules (repositories).

If it is the first time, you must run

```sh
$ git submodule init
```

To initialize submodules for the `Minitwit` repository.

## Minitwit.Frontend
A dockerized frontend application responsible for serving a view of the Minitwit application to the client.

## Minitwit.Backend
A dockerized backend application responsible for:
* Exposing a Minitwit Spec compliant API
* Internal/Server tools (i.e. flagtool.c)

## Minitwit.Storage
A dockerized MySQL database.