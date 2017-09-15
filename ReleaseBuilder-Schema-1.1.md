Version `1.1` is a backward compatible extension to the [schema v1.0](ReleaseBuilder-Schema-1.0).

# Global settings

## RELEASE_NAME_FREE_FORMAT

Formatting string with the positional arguments for a release package file name. It's similar to the
[`RELEASE_NAME_FMT`](ReleaseBuilder-Schema-1.0#release_name_fmt) and
[`RELEASE_NAME_WITH_BUILD_FMT`](ReleaseBuilder-Schema-1.0#release_name_with_build_fmt) settings, but
gives more flexibility. The important difference is that the free format uses the position placeholders
instead of `format` specifiers.

Note, that [meaning](https://msdn.microsoft.com/en-us/library/system.reflection.assemblyversionattribute%28v=vs.110%29.aspx#Anchor_6)
of the version components in C# and in the script (which follows the AVC notion) is different:

| C# component     | AVC tag | Placeholder |
| ----------------:| -------:| -----------:|
|        `<major>` | `MAJOR` |         {0} |
|        `<minor>` | `MINOR` |         {1} |
| `<build number>` | `PATCH` |         {2} |
|     `<revision>` | `BUILD` |         {3} |

I.e. in C# the full version looks like:
```
<major>.<minor>.<build number>.<revision>
```

And in AVC it looks like:
```
MAJOR.MINOR.PATCH.BUILD
```

If this setting is specified, then the legacy formatting parameters are ignored.

_Default_: None.