# Release Notes
## Growthware-Docker Version 1.0.0.0 (2026-11-??)
    Has beed updated to support/work with Net_Core Version 7.0.0.x
### New Features
- Added Release_Notes (this doc)
- Updated pull_Images.cmd to pull mcr.microsoft.com/dotnet/sdk:9.0 to mcr.microsoft.com/dotnet/sdk:10.0
- Updated code\Dockerfile.:
    1.) Now uses mcr.microsoft.com/dotnet/sdk:10.0 as the base image
    2.) Updated to now use NodeJs 26
    3.) Updated to clone the 7.0.0 growthware repository
    4.) Commented out the "dotnet dev-certs https" command (Appears to be unnecessary, but, causes an error)
- Updated docker-compose.yml changing the tags from 6_0_1 to 7_0_0 for both the growthware-code and growthware-db

### Improvements
- ??

### Known Bugs
- ??

### Bug Fixes
- ??
