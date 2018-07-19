These tools are used to automate the mod release publishing to the hosting site(s). It's not a big
deal to manually publish a file to just one site, but if there are multiple, then the process may
become boring and error prone.

# Overview

All the scripts follow the same paradigm:
* The mod version release description is extracted from a `CHANGELOG.md` file. The top block of
  the consecutive lines is assumed to be the description of the latest release (the changelog
  files usually host description for many versions). When the changelog has a custom format, the
  scripts can be adjusted to use a custom block breaker.
* The version number or tag (depends on the target site) is extracted from the release archive
  filename. If you've used [[Release builder script]], then the version is already in the name,
  and it matches the default pattern in the publishing script. You can provide your own
  extraction RegExp, though.
* Each script handles as much of the site specific details as possible. There are things you need
  to set only once and never get back to it:
  * The project identifiers that uniquely define your project on the site. This may also include
    extra site specific properties.
  * The authorization credentials. **NEVER** commit them to GitHub!!!
  * The naming pattern and the version tag extraction RegExp.
  * The `CHANGELOG.md` location. This file is the source of the release description.
* The only thing that you need to change on every release is the name of the release archive.
* The behavior of the scripts is determined via the command line flags, but you can pass them via
  a file to avoid the escaping issues:
    ```
    publish_script.py @args_file.txt
    ```

# Publishing scripts

All the scripts have four key flags:
* `--changelog`. The path to file with the latest changes to the mod.
* `--changelog_breaker`. The _RegExp_ to find the breaker point in the changelog. Every version of
  the mod is expected to use this separator to distinguish the versions.

  By default this flag is set to _RegExp_ `r'^\s*$'` which captures an empty line.
* `--archive`. The file name of the release archive. In most cases it's a `ZIP` archive. If you
  use the [[Release builder script]] to make the releases, then it's _always_ a `ZIP` archive.
* `--tag_extract`. The _RegExp_ to extract the versions information from the release archive name.
  Almost any publishing script wants to know which version it pushes to the site, the extracted
  value is the identifier of the version.

  Each script has a default value, but the exact extraction expression depends on the target site.
  Execute the script with `-h` argument to see the flags and their default values.

Also, all the scripts need to authorize the call. It's very site dependent. Some sites require an
_authorization token_, which needs to be created prior to the script execution. The other sites
require to provide the actual user/password credentials. Read carefully thru the publishing script
docstring, it has the examples.