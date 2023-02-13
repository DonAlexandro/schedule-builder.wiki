## Description
This script is used to set up a new app version, create a commit, and push those changes to GitHub if the appropriate parameter is provided.

## Requirements
* Bash interpreter
* [Node.js](https://nodejs.org/en/) 16+

> 💡 You can use [Vagrant](https://www.vagrantup.com/) for those purposes

## Usage
`bash release.sh [...parameters]`

## Parameters
Required:
* `--commit-message` - used to define the message of the feature commit

Optional:
* `--push, -p` - whether to push changes on GitHub
* `--help, -h, -?, --?` - show usage instruction

## Examples
`bash release.sh --commit-message="init commit"` - sets a new version and creates a new commit with the message "init commit"

`bash release.sh --commit-message="init commit" -p` - has the same behavior as the previous one, but it will also push changes to Github.

