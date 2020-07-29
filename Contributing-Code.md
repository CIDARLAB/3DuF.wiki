# Code Contribution Standards

Please refer to [CONTRIBUTION.md](https://github.com/CIDARLAB/3DuF/blob/master/CONTRIBUTING.md) first before reading the rest of this guide.

# Branch Explanations


|Name | Explanation|
|-----|------------|
|`master`|This branch is the release branch of the repository, only merge changes into this branch when a new release is set to come out|
|`dev`| This is the default development branch that contains stable development code and features which are slated for a release|
|`gh-pages`| This is the branch that is used for deploying 3DuF on github pages |


# Contribution Branch naming conventions

|Name| Explanation|
|----|------------|
|`bug-<issue #>`| This branch would address the specific issue described on the corresponding issue |
|`feature-<issue #>-<Description Text name>`| This branch would involve the development of the feature described in the issue|

# How to create a contribution branch
All contribution branches need to be created based on the `dev` branch, contributors should ensure that they have the latest version of the dev branch before they start creating a new branch based on `dev`. So in practice, the user would need to [fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) the repository and perform the following steps after making a local clone of the fork.

1. Switch to the dev branch - `git checkout dev`
2. Create a new branch based on the latest `dev` - `git checkout -b <new branch name>`
