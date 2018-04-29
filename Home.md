# Introduction:
This module will serve a simple way to stay up to date with all of the modules I've created.  I love the way VMware made it easy to stay on top of all of their Powershell modules using a simple bootstrap module.  As such, I'll be following a similar tactic.

# How this module will be used:
I will keep track of all changes to child modules at a high level with this repo.  I won't go into the specific details of what's new in a child module here, rather I'll simply highlight which modules have been updated, and link to the specific modules wiki for a list of changes.

# How the versioning works:

**Magor version:**
I will only increment the major version if there are breaking changes in one of the child modules.

**Minor version:**
This number will be incremented every time a new child module is created or if a child module has a new feature.  In the event that I increment a minor version, the revision number for this module will be reset to zero.

**Revision version:**
This number will be incremented every time a child module is has a revision change, or if I make a minor change to this module.

# How to retrieve this module:
The easiest way to access this module is to retrieve it from the Powershell public repository.  Fire up Powershell, and run the following commands depending on which action you attempting to perform.

**Install Module:**
`Install-Module -Name ECS.All`

**Upgrade and existing module:**
`Update-Module -Name ECS.All`

# Contributions:
Presuming someone wants to help make this module better or any of my child modules better, by all means it's appreciated.    Feel free to submit a pull request, and if everything checks out, I'll commit it, and also provide credit for your contributions.