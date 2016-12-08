
## FxGqlC

Analyse your text files with the power of the "Grep Query Language".

FxGqlC is an open source command line tool used to analyze text files with a language that is very similar to [SQL (Structured Query Language)](https://en.wikipedia.org/wiki/SQL). FxGqlC runs on any operating system that supports the [.net Framework](https://en.wikipedia.org/wiki/.NET_Framework), such as Microsoft Windows (using Microsoft .net) or Linux/MacOS (using [Mono](Mono_(software))).  It runs on 64-bit where available.  
The GQL language of FxGqlC is based on T-SQL, the SQL variant used in [Microsoft SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server).  
FxGqlC was originally developed for extracting useful information from huge log files in a very fast way. 

## Migration of documentation to GitHub

The FxGqlC documentation is being migrated from Google Sites to GitHub Wiki.

Most recent information can be found in this wiki.

Older information can be found at:
https://sites.google.com/site/fxgqlc/home

## Installation

### On Windows

The easiest is to use [Chocolatey](https://chocolatey.org/), since [FxGqlC is an approved Chocolatey package](https://chocolatey.org/packages/fxgqlc).

    # First, install Chocolatey (if this hasn't been done before)
    iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

    # Then, install fxgqlc
    choco install fxgqlc

## Reference

[Reference Overview](Reference Overview)

## Roadmap

[Roadmap](Roadmap)

## Licensing

[Licensing](Licensing)