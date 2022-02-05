# MLE Labgrid setup

###### tags: `labgrid`

## General

 - labgrid fork is in `/home/leddet/labgrid/` -> also used for remote project root
 - client venv is `/home/leddet/leddet-labgrid-venv/bin/active/`
 - distrebution is still the old (`/root/Exporter`...), also found in `/home/leddet/scripts/`

## Configs
 - pretty much the the same client config as root 
![](https://i.imgur.com/p8KSXZS.png)

## What has been done:

- added mqtt resource (+ added in `__init__.py`)
- added mqtt driver (+ added in `__init__.py`)
- added a subparser in `labgrid/remote/client.py`

## Next steps:

- add a exporter based on this fork to read the new resource
- modify client parser to actually represent what we need
