# Background

When supporting mods for Kerbal Space Program making a release archive is the most boring task. New
binaries need to be build, all files need to be compiled into a specific file structure, and,
eventually, it needs to be archived. Not to mention version control problem: you need to adjust
several files and rename the archive.

This script solves the problem! Thru a `.json` file you define the release files, and then just run
the script. It will automatically build new binaries, update version file (e.g. `.version`), and
pack the files into properly named archive.

As an example see [configuration for KIS](https://github.com/ihsoft/KIS/blob/master/Tools/release_setup.json).

# Running script

## Prerequisites

* Ensure your system can execute Python 2.7+ scripts.
  - Get Python downloads from here: https://www.python.org/download/releases/2.7/.
* Copy release script file
  [`KspReleaseBuilder.py`](../../tree/master/KspReleaseBuilder.py) into your
  tool's location. It's usually a location within the mod's repository (e.g. `/Tools`).
* Prepare shell script that will invoke compiler and build the binary:
  - You may use
    [`template_make_binary.cmd`](../../tree/master/template_make_binary.cmd)
    as a template.
* Setup project settings via JSON file:
  - You may use
    [`release_setup_template.json`](../../tree/master/release_setup_template.json)
    as a template for your project settings. Note that it won't load as-is. You need to remove comments
    from it first.
  - Required fields to be adjusted are `PACKAGE_NAME` and `SHELL_COMPILE_BINARY_SCRIPT`. All other
    fields may be left unchanged, and a [standard mod](#standard-folder-structure) will be built
   successfully.
* Setup project from the Python code:
  - Implement method `SetupBuildVariables` in module
    [`KspReleaseBuilder.py`](../../tree/master/KspReleaseBuilder.py). This method
    must adjust fields on the provided builder instance.
  - Required fields to be adjusted are `PACKAGE_NAME` and `SHELL_COMPILE_BINARY_SCRIPT`. All other
    fields may be left unchanged, and a [standard mod](#standard-folder-structure) will be built
    successfully.

## Examples of running script

### Building from standard settings file

Usually mod has just one release configuration. In this case settings may be setup thru a JSON file
with hardcoded name `release_setup.json`. Then, a short syntax can be used to invoke the building script.

When script and JSON file live in different directories:
```
d:
cd \ksp-mods\MyMod\Source
c:\myscripts\ksp\KspReleaseBuilder.py -J
```

When script and JSON file live in the same directory it's even more simple:
```
d:
cd \ksp-mods\MyMod\Tools
KspReleaseBuilder.py -J
```

### Building from a specific JSON file

When project has multiple configs in the same directory the required file may be defined via argument:
```
KspReleaseBuilder.py -j d:\ksp-mods\MyMod\Tools\my_settings.json
```

### Building via code

When configuration logic is too complex to define it via JSON a Python code can be used. The
configuration code should be declared in `KspReleaseBuilder.py` in method `SetupBuildVariables`:
```
def SetupBuildVariables(builder):
  builder.PACKAGE_NAME = 'MyMod'
  builder.SHELL_COMPILE_BINARY_SCRIPT = 'build_binary.cmd'
  # Setup other fields...
```

Then just invoke the scipt:
```
KspReleaseBuilder.py -c
```

### Making ZIP package

To instruct script creating ZIP package add argument `-p`
```
KspReleaseBuilder.py -J -p
```

By default script doesn't overwrite existing package. If you need to overwrite it either drop the
old version manually or ask script doing it:
```
KspReleaseBuilder.py -J -p -o
```

# JSON settings

JSON file allows setting and overriding values of almost all public fields of the builder. It's the most
convenient and highly recommended way to define builds.

## Schema version

From version to version meaning and availability of settings may change:
* Old setting may change its behavior and effect.
* New settings may be introduced.
* Old settings may be removed.

To mitigate incompatibility issues every JSON file must have a special field `JSON_SCHEMA_VERSION`.
Release script will use this information to determine if it can handle the settings. Version numbering
agreement is the following:
* `MAJOR` number changes when incompatible changes are made. E.g. script that handles schema version
  `2.0` will not be able to work with schema `1.x` or `3.x`.
* `MINOR` number changes when backward compatibility is retained. E.g. script that handles schema version
  `1.2` will be able to also handle versions `1.0` and `1.1`, but not `1.3` or higher.

To obtain supported schema version run:
```
KspReleaseBuilder.py --version
```

## Schema settings

Depending on the schema version, different configuration options are available. See the help on a specific
version below:
* [Version 1.0](../wiki/ReleaseBuilder-Schema-1.0)
* [Version 1.1](../wiki/ReleaseBuilder-Schema-1.1)

## Using older versions

It's usually better to always have the latest version of the script, and update the settings to the new
schema version as needed. However, you may decide not to upgrade the settings and get the last compatible
version instead. Use the table below to find the compatible script version.

| Schema version | Script version |                        Latest version |
|---------------:|---------------:|--------------------------------------:|
|            1.0 |            2.0 | [Link](../releases/tag/builder_2.0.0) |
|            1.1 |           2.1+ |   [Link](../releases/tag/builder_2.1) |

# Code settings

See comments in the source of `KspReleaseBuilder.py`. Do __not__ access or change private fields or methods
of the builder.

Also, note that upgrading to the new version of the script will not be as easy as if you used JSON settings.

# Standard folder structure

Release script can work with almost any setup but if your mod source files are organized in a standard way
then you may use template JSON file with little or no changes. Here is how usual source structure looks like:

* `\` - project root.
  * _Optional_. `README.md` or `README.txt` files that describe the mod.
  * _Optional_. `LICENSE.md` or `LICENSE.txt` files that describe mod's license.
  * _Optional_. `Binaries` - various third-party libraries needed for the mod (e.g. `MiniAVC`).
  * _Optional_. `Deps` - mods that are required for your mod to run. It's usually minimum versions that let
    your mod to load. You have to explicitly instruct users that they need installing fresh versions of these
    mods but providing some will make setup less painful. Note that when using CKAN these dependent mods will
    be ignored, and CKAN will install dependencies based on `.netkan` configuration.
  * _Optional_. `PluginData` - mod configs that don't need to be indexed by the game.
  * _Optional_. `Parts` - part definitions.
  * _Optional_. `Patches` - [`ModuleManager`](https://github.com/sarbian/ModuleManager) configs that update
    game database.
  * _Required_. `Source` - C# sources.
  * _Optional_. `Tools` - folder for various tools like the release script.

