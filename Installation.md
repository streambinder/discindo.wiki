# Installation

Chopper is written using Python and has been thought to be free from every external plugin. So you won't need anything else but its source code to run it.

## Package manager

Installation from repositories is only available for Solus-Project users which have enabled [`ashtray`](/doc/ashtray) repository:

```bash
eopkg it -y chopper
```

## Run latest source code

```bash
git clone https://github.com/streambinder/chopper.git
cd chopper
zeus install || python3 setup.py install
chopper -h
```