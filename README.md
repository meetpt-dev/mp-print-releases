# MeetPoint Print — releases

Release packages and the auto-update feed of **MeetPoint Print**, the MeetPoint print-station app
(Windows and macOS). This repository holds **no source code**: every release is built and published
here by the CI of the private source repository.

- **Download page:** <https://print.meetpoint.si> (also <https://meetpt-dev.github.io/mp-print-releases/>). It picks the right
  installer for your computer from the newest release. The page itself is `index.html` in this repository.
- **Files:** Windows `MeetPointPrint-win-<channel>-Setup.exe`; macOS `.pkg` for Apple silicon
  (`MeetPointPrint-osx-arm64-<channel>-Setup.pkg`) or Intel (`MeetPointPrint-osx-x64-<channel>-Setup.pkg`); `-Portable.zip`
  for each. `<channel>` is `beta` or `stable`.
- **Channels:** `stable` (customers) and `beta` (internal testing).
- **Updates:** an installed app checks this feed at start and installs a new version only while it is not
  printing for an event that is running today.

Questions: MeetPoint support.
