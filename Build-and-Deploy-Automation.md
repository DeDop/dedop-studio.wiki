# Background
There are two components in DeDop software: **backend/cli** and **front end**. The backend component can be used by itself. It comprises mostly Python codebase and can be found in [dedop-core](https://github.com/DeDop/dedop-core). The frontend component, however, has a dependency on the backend component. It is basically a frontend desktop application that uses Electron with multiple web technologies behind it. The codes are written in Typescript. 

# Automation
The target operating system for DeDop Software Windows, OSX, and Linux. Due to this multi-platform nature of the software, we want to ensure that build and deployment automation is in place. For this, we have utilised Travis CI and Appveyor for the builds. Deployment is done after each build (for the backend element) to Anaconda Cloud.

# Current Automation Status (02.03.2017)
- [x] backend build Linux [![Build Status](https://travis-ci.org/DeDop/dedop-conda.svg?branch=master)](https://travis-ci.org/DeDop/dedop-conda)
- [x] backend build OSX [![Build Status](https://travis-ci.org/DeDop/dedop-conda.svg?branch=master)](https://travis-ci.org/DeDop/dedop-conda)
- [x] backend build Windows [![Build status](https://ci.appveyor.com/api/projects/status/t5kgos0p7d6gs3dn?svg=true)](https://ci.appveyor.com/project/hans-permana/dedop-conda)
- [x] backend conda upload Linux [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop/badges/version.svg)](https://anaconda.org/dedop/dedop)
- [x] backend conda upload OSX [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop/badges/version.svg)](https://anaconda.org/dedop/dedop)
- [x] backend conda upload Windows [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop/badges/version.svg)](https://anaconda.org/dedop/dedop)
- [x] backend installer upload Linux [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop-installer/badges/version.svg)](https://anaconda.org/dedop/dedop-installer)
- [x] backend installer upload OSX [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop-installer/badges/version.svg)](https://anaconda.org/dedop/dedop-installer)
- [x] backend installer upload Windows [![Anaconda-Server Badge](https://anaconda.org/dedop/dedop-installer/badges/version.svg)](https://anaconda.org/dedop/dedop-installer)
- [ ] frontend installer build Linux
- [ ] frontend installer build OSX
- [ ] frontend installer build Windows
- [ ] frontend installer upload Linux
- [ ] frontend installer upload OSX
- [ ] frontend installer upload Windows

# Frontend installation workflow
There are two options:
## Electron installer with bundled backend
The backend component is bundled into the front end installer. The installation workflow is as follows:

1. One click electron install
2. Internally it will check if there is an existing DeDop backend
    * if not, install backend
3. Start backend component
4. Start front end

### Advantages

* there is only one installer - offline installation is possible
* no need to download the extra component - faster installation

### Disadvantages

* installer is really fat (ca. 1GB) - takes longer to build and to download the installer, may also be a space issue in the Anaconda cloud
* backend component installation has to run under the same privilege as the frontend installation

## Electron installer by itself
The backend component is available as a separate component, so front end installer will have purely front end components.

1. One click electron install
2. Internally it will check if there is an existing DeDop backend
    * if not, download backend installer
    * after download is finished, install backend
    * if not successful (eg. due to permission issue), then exit front end installation
3. Start backend component
4. Start front end 

### Advantages

* front end installer is purely for front end component - smaller in size

### Disadvantages

* first time installation will need to download the backend installer