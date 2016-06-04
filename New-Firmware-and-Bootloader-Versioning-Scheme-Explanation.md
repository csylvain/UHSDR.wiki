How we use version numbers for our builds:

We use a simple three number scheme: MAJOR.MINOR.PATCH

The MAJOR number is used to indicate significant changes to the firmware 
(i.e. very different UI concepts, changed hardware support which may 
remove or add support for some devices/mods). Expect this to change not 
very often.

The MINOR number is used to indicate two  things: All even numbers 
represent a released build. Odd numbers are development builds with a 
high change frequency. Expect this number to change frequently.

The PATCH number: For released builds (all releases with an even MINOR number) usually 0, but may be 
increased if the release itself is bug fixed (instead of just making a 
new release with a higher MINOR number). For development builds this  
number is increased relatively often but not with every build.

All builds contain a time stamp of the build time, so all published 
builds can be distinguished from each other.

For release builds we will implement a staging concept following the 
Github Release concept which provides the concept of pre-releases (beta 
releases). Prereleases will have the number of the upcoming target release.

If you want to report an issue, please indicate the version number (or 
git commit id) of the firmware build in which you detected the issue.

Daily snapshots do **not** have own version numbers! It would be much more work for me to me - sometimes I release up to 5 daily snapshots a day. So f you want to partcipate in daily snapshot testing the only way of identifying is the build date/time, which is shown in yellow numbers below version. Version stays constantly of last released version (testing or stable).