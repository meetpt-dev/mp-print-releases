# MeetPoint Print — releases

Release packages and the auto-update feed of **MeetPoint Print**, the MeetPoint print-station app
(Windows and macOS). This repository holds **no source code**: every release is built and published
here by the CI of the private source repository.

- **Download:** the newest release under *Releases* on the right. Windows: `MeetPointPrint-win-Setup.exe`;
  macOS: the `.pkg` for Apple silicon (`osx-arm64`) or Intel (`osx-x64`).
- **Channels:** `stable` (customers) and `beta` (internal testing).
- **Updates:** an installed app checks this feed at start and installs a new version only while it is not
  printing for an event that is running today.

Questions: MeetPoint support.
