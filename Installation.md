# Installation

Discindo is written using Python and has been thought to be free from every external plugin. So you won't need anything else but its source code to run it.

## Package manager

Installation from repositories is only available for Solus-Project users which have enabled [Theca](/doc/theca) repository:

```bash
eopkg it -y discindo
```

## Run latest source code

```bash
git clone https://github.com/streambinder/discindo.git
make -C discindo install || python3 discindo/setup.py install
discindo -h
```