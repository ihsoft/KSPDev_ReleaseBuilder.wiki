These tools are used to automate the mod release publishing to the hosting site(s). It's not a big
deal to manually publish a file to just one site, but if there are multiple, then the process may
become boring and error prone.

# Overview

All the scripts follow the same paradigm:
* The mod version release description is extracted from a `CHANGELOG.md` file. The top block of
  the consecutive lines is assumed to be the description of the latest release (the changelog
  files usually host descriptions for many versions). When the changelog has a custom format, the
  scripts can be adjusted to use a custom block breaker.
* The version number or tag (depends on the target site) is extracted from the release archive
  filename. If you've used [[Release builder script]], then the version is already in the name,
  and it matches the default pattern in the publishing script. You can provide your own
  extraction _RegExp_, though.
* Each script handles as much of the site specific details as possible. There are things you need
  to set only once and never get back to it:
  * The project identifiers that uniquely define your project on the site. This may also include
    extra site specific properties.
  * The authorization credentials. **NEVER** commit them to GitHub!!!
  * The naming pattern and the version tag extraction _RegExp_.
  * The `CHANGELOG.md` location. This file is the source of the release description.
* The only thing that you need to change on every release is the name of the release archive.
* The behavior of the scripts is determined via the command line flags, but you can pass them via
  a file to avoid the escaping issues:
    ```
    publish_script.py @args_file.txt
    ```

# Publishing scripts

All the scripts have four common flags:
* `--changelog`. The path to file with the latest changes to the mod.
* `--changelog_breaker`. The _RegExp_ to find the breaker point in the changelog. Every version of
  the mod is expected to use this separator to distinguish the versions.

  By default this flag is set to _RegExp_ `r'^\s*$'` which captures an empty line.
* `--archive`. The file name of the release archive. In most cases it's a `ZIP` archive. If you
  use the [[Release builder script]] to make the releases, then it's _always_ a `ZIP` archive.
* `--tag_extract`. The _RegExp_ to extract the versions information from the release archive name.
  Almost any publishing script wants to know which version it pushes to the site. The extracted
  value is the identifier of the version.

  Each script has a default value, but the exact extraction expression depends on the target site.
  Execute the script with `-h` argument to see the flags and their default values.

Also, all the scripts need to authorize the call. It's very site dependent. Some sites require an
_authorization token_, which needs to be created prior to the script execution. The other sites
require to provide the actual user/password credentials. Read carefully thru the publishing script
docstring, it has the examples.

## GitHub

All the mods are expected to be hosted publicly, which almost always means GitHub. However, not all
authors choose to publish the releases there (which is totally fine!). This script is intended for
those, who _does_ want publishing the mod releases on GitHub.

```
usage: PublishGitHub.py [-h] --user <GitHub user> --repo <GitHub repo> --token
                        <Personal Access Token> --changelog <file path>
                        --archive <file path> [--tag_extract <regexp>]
                        [--changelog_breaker <regexp>] [--title <pattern>]
                        [--as_draft]

Publishes the release to a GitHub repository.

optional arguments:
  -h, --help            show this help message and exit
  --user <GitHub user>  the user name on GitHub
  --repo <GitHub repo>  the repository name on GitHub
  --token <Personal Access Token>
                        the token to authorize in API. To obtain this token go
                        to the repository on GitHub, choose:
                        "Settings/Developer settings/Personal access tokens".
                        Generate a token with permision "repo".
  --changelog <file path>
                        the file to get the release description from. The top
                        lines till the first empty line are taken. The
                        description is expected to use the 'markdown' syntax.
  --archive <file path>
                        the archive file to publish.
  --tag_extract <regexp>
                        the RegExp to extract the version tag from the archive
                        name. [Default: .+?_v(.+?)\.zip]
  --changelog_breaker <regexp>
                        the RegExp to detect the end of the release
                        description in the CHANGELOG. This expression is
                        applied per the file line. [Default: ^\s*$]
  --title <pattern>     the pattern to build the release name. Use placeholder
                        {tag} for the version tag. If omitted, then the file
                        name is used as the one. Example: "NewName_{tag}".
  --as_draft            forces the created release to be draft
```

For more details and examples see the
[script docstring](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/PublishGitHub.py).
Also, see
[the proposed template](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/template_publish_github.cmd)
for this script.

The suggested way of using this script is creating a _DRAFT_ release. It allows you to finalize all
the release specific file commits before actually close the branch.

## CurseForge

This script publishes the release to the designated `CurseForge` project for the selected KSP versions.
CurseForge allows assigning a mod to the multiple KSP versions, so you can provide a _RegExp_ that
matches multiple of them (_hint_: consider using "latest_all_builds").

```
usage: PublishCurseForge.py [-h] --project <project ID> --token <API token>
                            --changelog <file path> --archive <file path>
                            [--title <pattern>]
                            [--versions <"latest" | "latest_all_builds" | regexp>]
                            [--changelog_breaker <regexp>]
                            [--tag_extract <regexp>]

Publishes the release to a Kerbal CurseForge project.

optional arguments:
  -h, --help            show this help message and exit
  --project <project ID>
                        the ID of the project to publish to. To get it, go to
                        the project overview on CurseForge.
  --token <API token>   the token to authorize in API. To obtain this token go
                        to the mod's profile on Forge, choose:
                        "Account/Preferences/My API Tokens"
  --changelog <file path>
                        the file to get the release description from. The top
                        lines till the first empty line are taken. The
                        description is expected to use the 'markdown' syntax.
  --archive <file path>
                        the archive file to publish.
  --title <pattern>     the pattern to build the release name. Use placeholder
                        {tag} for the version tag. If omitted, then the file
                        name is used as the one. Example: "NewName_{tag}".
  --versions <"latest" | "latest_all_builds" | regexp>
                        the pattern to match the target KSP versions. If
                        "latest" is specified, then a single version is used -
                        the most recent one. If "latest_all_builds" is
                        specified, then all builds of the latest version are
                        used (e.g. "1.4.*"). [Default: latest_all_builds]
  --changelog_breaker <regexp>
                        the RegExp to detect the end of the release
                        description in the CHANGELOG. This expression is
                        applied per the file line. [Default: ^\s*$]
  --tag_extract <regexp>
                        the RegExp to extract the version tag from the archive
                        name. [Default: .+?_(v.+?)\.zip]
```

For more details and examples see the
[script docstring](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/PublishCurseForge.py).
Also, see
[the proposed template](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/template_publish_curseforge.cmd)
for this script.

_NOTE_, that the published version becomes active immediately. However, it will take some time for
the CurseForge engine to check and approve it. So there will be some delay between executing this
script and the mod version to be actually available to the world.

## Spacedock

This script publishes the release to the designated `Spacedock` mod for the selected KSP version.
Spacedock allows assigning a mod to the exactly one version of KSP, so your _RegExp_ has to be very
specific. However, for most of cases, the value "latest" does the trick.

```
usage: PublishSpacedock.py [-h] --project <project ID> --changelog <file path>
                           --archive <file path>
                           [--ksp_version <"latest" | regexp>]
                           [--changelog_breaker <regexp>]
                           [--tag_extract <regexp>] [--login <SD login>]
                           [--pass <SD password>]

Publishes the release to a Spacedock mod.

optional arguments:
  -h, --help            show this help message and exit
  --project <project ID>
                        the ID of the project to publish to. To get it, go to
                        the mod overview on Spacedock and extract the number
                        from the URL: /mod/<project ID>/...
  --changelog <file path>
                        the file to get the release description from. The top
                        lines till the first empty line are taken. The
                        description is expected to use the 'markdown' syntax.
  --archive <file path>
                        the archive file to publish.
  --ksp_version <"latest" | regexp>
                        the RegExp pattern to match the target KSP version. If
                        set to the keyword "latest", then the script will use
                        the maximum version, known to Spacedock. [Default:
                        latest]
  --changelog_breaker <regexp>
                        the RegExp to detect the end of the release
                        description in the CHANGELOG. This expression is
                        applied per the file line. [Default: ^\s*$]
  --tag_extract <regexp>
                        the RegExp to extract the version tag from the archive
                        name. [Default: .+?_v(.+?)\.zip]
  --login <SD login>    the login for the Spacedock account. If not set, then
                        it will be asked in the command line.
  --pass <SD password>  the password for the Spacedock account. If not set,
                        then it will be asked in the command line.
```

For more details and examples see the
[script docstring](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/PublishSpacedock.py).
Also, see
[the proposed template](https://github.com/ihsoft/KSPDev_ReleaseBuilder/blob/master/template_publish_spacedock.cmd)
for this script.

_NOTE_, that the new version becomes visible to the world _immediately_, and all the followers get notified.