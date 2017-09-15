# Base paths

These paths are internal to the builder and cannot be changed or directly accessed. Though, they are
important for understanding of how other paths are constructed.

## __ABS_SCRIPT_ROOT

* When script works in [mode `-c`](https://github.com/ihsoft/KSPDev/wiki/ReleaseBuilder#building-via-code)
  this path is set to a directory where the script is executed from.
* When script works in mode `-j` or `-J` this path is set to a directory where the settings file is stored.

## __ABS_PROJECT_ROOT

This is an absolute path to the repository root. Usually, "repository" has the same meaning as on GitHub.
Though, for the script it's just a root directory from where all source and release paths are resolved.

# Global settings

## PACKAGE_NAME

Name to identify the mod in the game. This value is used in many default settings (see below). It's OK
not to define this value but in this case all other settings must be explicitly specified.

_Default_: None.

## RELEASE_NAME_FMT

Format string which accepts _three_ arguments to construct ZIP archive name. The provided arguments are
integers: `MAJOR`, `MINOR` and `PATCH`. Returned name must have no file extension.

This setting supports macros resolution (see [macros](#Structure paths)).

_Default_: `{PACKAGE_NAME}_v%d.%d.%d`

## RELEASE_NAME_WITH_BUILD_FMT

Format string which accepts _four_ arguments to construct ZIP archive name. The provided arguments are
integers: `MAJOR`, `MINOR`, `PATCH` and `BUILD`. Returned name must have no file extension.

This setting supports macros resolution (see [macros](#Structure paths)).

_Default_: `{PACKAGE_NAME}_v%d.%d.%d_build%d`

# Global paths

Unless specifically mentioned all paths are _relative_. In case of path starts from prefix `/` (root)
the prefix is silently ignored and the path is still handled as relative.

## SHELL_COMPILE_BINARY_SCRIPT

An executable which will be called to build the project's binaries in release mode.

_Relative to_: [`__ABS_SCRIPT_ROOT`](#__ABS_SCRIPT_ROOT)

_Default_: This setting doesn't have default value and ___must___ be initialized to run the script.

## PROJECT_ROOT

Specifies path to the repository root. This path can be either relative or absolute.

A special value is allowed for this setting: `#github`. In this case script assumes that
[`__ABS_SCRIPT_ROOT`](#__ABS_SCRIPT_ROOT) is located somewhere in a GitHub repository hierarchy. It will
search up to the folder structure until `.git` folder is found. The found parent will become project's
root. The value of this setting will get updated to match the found path. E.g. if
[`__ABS_SCRIPT_ROOT`](#__ABS_SCRIPT_ROOT) was `c:\test\a\b\c` and GitHub repository is found at `c:\test\a`
then new value of project root will be `..\..`.

_Root_: As specified in the value. E.g. value `c:\ksp\mods` will set project root to this path.

_Relative to_: [`__ABS_SCRIPT_ROOT`](#__ABS_SCRIPT_ROOT)

_Default_: `#github`.

_Important_. Repository root is used to do safety checks for the read operations. Script will not be allowed
to read any file above this path.

## SOURCE

Path to the mod's C# sources. This path is usually where C# project file is located.

_Relative to_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Default_: `Source`

## RELEASE

Path where release structure will be constructed. Basically, it's just a temporary folder where all
files are organized into the structure that is expected in the game's root. I.e. the first and the
only folder in this path will be `GameData`.

_Relative to_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Default_: `Release`

_Important_. Release root is used to do safety checks for the write operations. Script will not be
allowed to (over)write or delete any file above this path.

## ARCHIVE_DEST

Path where resulted ZIP file will be stored (when requested).

_Relative to_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Default_: `` (empty)

# Structure paths

These paths are used to construct release structure. They all support _macros resolution_. Macro is a
specially formatted string that instructs script to use value from another path or setting. E.g. string
`test_{PROJECT_ROOT}_test` will get resolved into `test_TEST_test` given [`PROJECT_ROOT`](PROJECT_ROOT)
is set to value `TEST`.

Paths allow root reference (prefix `/`). It's not actual root in the filesystem. What is "root" depends
on the specific path.

It's OK to use upcasts in the path (`..`). Though, after all macros are resolved the final absolute path 
must not go above the root declared for that path. E.g. if path's root is set to `c:\ksp\mod` and path
resolution gives `c:\ksp` then it'll raise an error.

Unless explicitly specified the path cannot be empty. If it is the script will fail.

## ASSEMBLY_INFO_FILE

Assembly info file to extract version numbers from. Don't forget to update this file before starting
building release. Version is extracted from `AssemblyVersion` annotation:
```
[assembly: AssemblyVersion ("1.2.3.4")]
```

Last number in the version (`BUILD`) is allowed to be omitted:
```
[assembly: AssemblyVersion ("1.2.3")]
```

When `BUILD` number is not present a different archive name is generated. When updating MiniAVC version
file `BUILD` is assumed to be `0`.

_Root_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Relative to_: [`SOURCE`](#SOURCE)

_Default_: `Properties/AssemblyInfo.cs`

## COMPILED_BINARY

Path to the release's binary. If it doesn't exist then script fails.

_Root_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Relative to_: [`SOURCE`](#SOURCE)

_Default_: `bin/Release/{PACKAGE_NAME}.dll`

## MINIAVC_VERSION_FILE

Version file to be updated during the build. File format is equivalent to MiniAVC
[definition](http://ksp.cybutek.net/miniavc/Documents/README.htm). This path can be set to empty string
to indicate that no version update is needed.

_Root_: [`PROJECT_ROOT`](#PROJECT_ROOT)

_Relative to_: [`SOURCE`](#SOURCE)

_Default_: `/{PACKAGE_NAME}.version`

## RELEASE_MOD_FOLDER

Base folder for the mod's release files within `GameData`.

_Root_: Not supported. Root prefix will be ignored.

_Relative to_: `{RELEASE}/GameData`

_Default_: `{PACKAGE_NAME}`

## STRUCTURE

Structure is defined as a dictionary where _key_ specifies path in the release folder and _value_ is an array
of path _patterns_ to find files and folders. Items found by patterns will be copied into the related release
folders.

Keys are sorted before handling so what top most folder is handled before its children.

### Release paths (keys)

Key designates where to store found sources. If no sources were found then release folder will _not_
be created.

_Root_: `{RELEASE}/GameData`

_Relative to_: `{RELEASE_MOD_FOLDER}`

### Source path patterns (values)

Patterns follow Python `glob.glob` [path patterns](https://docs.python.org/2/library/glob.html)
syntax. If pattern hits a folder then the entire folder will be copied into the release folder. If it's
just one file then only this file is copied.

_Root_: `{PROJECT_ROOT}`

_Relative to_: `{SOURCE}`

#### Caveats

Be careful when composing patterns. Sometimes they may behave in a way you don't expect. E.g. consider
these two setups:
```
"STRUCTURE" : {
  "Parts": [
    "/Parts/*"
  ]
}
```
```
"STRUCTURE" : {
  "Parts": [
    "/Parts",
  ]
}
```

While they may look equal they are _not_! Pattern `/Parts/*` matches _files_ in source folder `Parts`, and
these files will be copied into release folder `Parts`. Pattern `/Parts` matches _folder_ `Parts` in the
repository folder. As a result, the release structure will be `Parts/Parts/...`.

#### Patterns that find nothing

If pattern finds no entities then an error is generated. To avoid it (e.g. when copying optional resources) add
prefix `?` to the pattern:
```
"STRUCTURE" : {
  "": [
    "?/README.txt"
  ]
}
```

#### Dropping some copied targets

Sometimes there is a directory with lots of files, and only a few of them don't need to go into the release.
Instead of listing every single file specifically you may use a _cleanup_ pattern. Such patterns are always
handled last in the sequence. It's OK for the cleanup pattern to not find anything.
```
"STRUCTURE" : {
  "Parts": [
    "/Parts/*",
    "-README.txt"
  ]
}
```

#### Dealing with the special files

When the project folders have the files that are not intended to be released (e.g. a `README` file which
describes the folder), a trick can be used to not have them copied: give them the names starting from
`.` (dot), e.g. `.README.md`. A usual `*` pattern won't see these files, so they will not be copied.

In order to copy the special files, should you need it to happen, just add an extra pattern `.*`, or provide
the exact file name (preferred).