You have several options how to integrate _ttn-esp32_ as a component into your project:


# Option 1: Download zip file and copy contents into _components_ folder

That's the option presented on the [Get Started page](Get-Started):

- Download _ttn-esp32_ as a zip file from https://github.com/manuelbl/ttn-esp32/archive/master.zip
- Unzip the file
- Copy the _ttn-esp32_ folder into the _components_ folder of your project


# Option 2: Download zip file and add it to *EXTRA_COMPONENT_DIRS*

Instead of copying the contents of the zip file, you add it to the environment variable `EXTRA_COMPONENT_DIRS`. You can either set the variable system-wide, set it in the shell where you build your app or set it in the `Makefile`.

- Download _ttn-esp32_ as a zip file from https://github.com/manuelbl/ttn-esp32/archive/master.zip
- Unzip the file
- Set the environment variable `EXTRA_COMPONENT_DIRS`
   - Linux/MacOS shell: `export EXTRA_COMPONENT_DIRS=~/Documents/ttn-esp32`
   - Makefile: `EXTRA_COMPONENT_DIRS := $(HOME)/Documents/ttn-esp32`


# Option 3: Clone the repository and add it to *EXTRA_COMPONENT_DIRS*

Instead of downloading the zip file, you can clone the _ttn-esp32_ repository. That way, you can easily stay up-to-date with the latest enhancements and bug fixes. The _ttn-esp32_ is referenced by the environment variable `EXTRA_COMPONENT_DIRS`, which you can either set the variable system-wide, set it in the shell where you build your app or set it in the `Makefile`.

- `git clone https://github.com/manuelbl/ttn-esp32.git`
- Set the environment variable `EXTRA_COMPONENT_DIRS`
   - Linux/MacOS shell: `export EXTRA_COMPONENT_DIRS=~/Documents/ttn-esp32`
   - Makefile: `EXTRA_COMPONENT_DIRS := $(HOME)/Documents/ttn-esp32`


# Option 4: Add it as a git submodule

If your app's source code is already managed by git, then you can add _ttn-esp32_ as a git submodule:

```
git submodule add https://github.com/manuelbl/ttn-esp32.git components/ttn-esp32
git submodule update --init --recursive
```
