## Prerequisites

FxGqlC depends on the .net CLR.  
* On most Windows systems, the .net Framework is already present.  
* On Linux/MacOS, you can install Mono or Microsoft .net Core (not tested yet).

## Windows

By far, the easiest way is to use [Chocolatey](https://chocolatey.org/), since [FxGqlC is an approved Chocolatey package](https://chocolatey.org/packages/fxgqlc).

    # First, install Chocolatey (if this hasn't been done before)
    iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

    # Then, install fxgqlc:
    choco upgrade fxgqlc
    #   (this upgrade command installs fxgqlc if it is not already installed)

    # The chocolatey package moderators take their time to approve the 
    # packages thoroughly.   To get the latest (not-yet-approved) version, 
    # you can bypass moderation by adding the version, e.g. 
    choco upgrade fxgqlc -version 2.6.0

    # Early adopters can install pre-release versions of fxgqlc:
    choco upgrade fxgqlc -pre

    # To uninstall fxgqlc, just run:
    choco uninstall fxgqlc

Concerning non-approved packages: *"Until approved, you should consider this package version unsafe - it could do very bad things to your system (it probably doesn't but you have been warned, that's why we have moderation)."*

Alternatively, you can use [ChocolateyGUI](https://github.com/chocolatey/ChocolateyGUI/blob/develop/README.md) to search and install fxgqlc.

## Linux (Debian / Ubuntu)

We haven't yet created a PPA (this is on the roadmap, [#53](https://github.com/WimObiwan/FxGqlC/issues/53)). There is a DEB package that can be downloaded from the Release.  Just double click the DEB file to initiate the install, or using the command line, run: `sudo dpkg -i <DEB_PACKAGE>`.  The package installs FxGqlC in `/opt/FxGqlC/`.

    # installation:
    cd /tmp
    wget https://github.com/WimObiwan/FxGqlC/releases/download/v2.6.0/fxgqlc-2.6.0.deb
    sudo dpkg -i fxgqlc-2.6.0.deb

    # run:
    /opt/FxGqlC/FxGqlC.exe

    # to remove:
    sudo dpkg -r fxgqlc

## Cross platform / *XCopy deployment* / Portable Application

Download `fxgqlc-x.y.z.zip` or `fxgqlc.x.y.z.tar.gz` from the [releases](https://github.com/WimObiwan/FxGqlC/releases), and extract it anywhere you need it.