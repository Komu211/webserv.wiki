# Workflow
## Branches
### Main (master)
* Non-pushable - need to create pull request (You don't need anyone else for completing it though)
* Major version revisions
* Should always be updated from develop (or alternatively hotfix-\*) branch
### Develop (dev)
* Holds the most recent version with completely or partially working features
* We should keep it actually somewhat wotking
* It is pushable and can be updated directly, but it's better to use feature-branches
### Feature branches (ServerConfig, Messages, ...) 
* Should be the primary place to develop new parts of the server
* Name should be at least somewhat adequate
* Should be first merged into Develop

## Clang-format
* Is pushed to repo
* Is not set in stone - feel free to adjust to your preference

## Commit messages 
* **NEED TO CONTAIN EMOJIS**

## Comments
* Ideally add more comments for making it easier for others to understand
* If unsure, lean towards too many than too few
* Also after `#include <>` (e.g., name of function/macro used from the header), unless obvious such as `#include <vector>`

## Wiki
* Feel free to add whatever you find useful