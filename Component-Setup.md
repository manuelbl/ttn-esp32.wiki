You have several options how to integrate _ttn-esp32_ as a component into your project:


## Option 1: Download zip file and copy contents into _components_ folder

That's the option presented on the [Get Started page](Get-Started):

- Download _ttn-esp32_ as a zip file from https://github.com/manuelbl/ttn-esp32/archive/master.zip
- Unzip the file and rename the unpacked folder to _ttn-esp32_
- Copy the _ttn-esp32_ folder into the _components_ folder of your project


## Option 2: Download zip file and add it to *EXTRA_COMPONENT_DIRS*

Instead of copying the contents of the zip file, you add it to the build system variable `EXTRA_COMPONENT_DIRS` in `CMakeLists.txt`.

- Download _ttn-esp32_ as a zip file from https://github.com/manuelbl/ttn-esp32/archive/master.zip
- Unzip the file and rename the folder to _ttn-esp32_
- Edit `CMakeLists.txt` in the root directory of your project so `EXTRA_COMPONENT_DIRS` includes the path to the downloaded folder:

```
list(APPEND EXTRA_COMPONENT_DIRS "/Users/me/Documents/ttn-esp32")
```


## Option 3: Clone the repository and add it to *EXTRA_COMPONENT_DIRS*

Instead of downloading the zip file, you can clone the _ttn-esp32_ repository. That way, you can easily stay up-to-date with the latest enhancements and bug fixes. The _ttn-esp32_ is referenced by the build system variable `EXTRA_COMPONENT_DIRS` in `CMakeLists.txt`.

- `git clone https://github.com/manuelbl/ttn-esp32.git`
- Edit `CMakeLists.txt` in the root directory of your project so `EXTRA_COMPONENT_DIRS` includes the path to the downloaded folder:

```
list(APPEND EXTRA_COMPONENT_DIRS "/Users/me/Documents/ttn-esp32")
```


## Option 4: Add it as a git submodule

If your app's source code is already managed by git, then you can add _ttn-esp32_ as a git submodule:

```
git submodule add https://github.com/manuelbl/ttn-esp32.git components/ttn-esp32
git submodule update --init --recursive
```
