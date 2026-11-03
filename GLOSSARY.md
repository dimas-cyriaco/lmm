# Linux CLI Mod Management

Language for the mod-management workflow and its sandbox learning
implementation.

## Language

**Mod**: A separately identified collection of files intended to change a game.
Its imported identity is distinct from whether its files are currently deployed.

**Mod source**: The original local directory or acquired package from which a
mod is imported. It is not the manager's staged copy.

**Staging directory**: Manager-owned storage containing independent imported mod
contents before or between deployments. _Avoid_: Game directory, deployment
destination

**Deployment destination**: A configured directory in which mod files take
effect. In the first milestone it is a stub game directory, not the real Skyrim
installation. _Avoid_: Staging directory

**Import**: The operation that brings a mod's contents into staging without
changing its deployment destination. _Avoid_: Deploy, enable

**Deploy**: The operation that places the selected mod files into a deployment
destination. _Avoid_: Import

**Undeploy**: The operation that withdraws a mod's managed destination files
while retaining its staged contents. _Avoid_: Forget, uninstall

**Forget**: The operation that removes an undeployed mod from the manager's
staged inventory. _Avoid_: Undeploy, uninstall

**File priority**: The ordering that determines which mod supplies a destination
file when several mods provide the same path. _Avoid_: Plugin load order

**Plugin load order**: The game's ordering of activated plugin files, distinct
from the priority used to deploy overlapping mod files. _Avoid_: File priority

**Sandbox**: An isolated collection of stub mod sources and a stub game
directory used to exercise the manager without touching a real game
installation.
