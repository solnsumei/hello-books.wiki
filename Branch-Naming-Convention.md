#Branch Naming

The main repository will always hold two evergreen branches:
- master
- development

The different types of supporting branches we may use are:
- Chore branches
- Feature branches
- Bug branches
- Release branches

Branches being created should have the following format:

< story type >/< story id >/< 3-4 word story description >

#Example

chore/111504508/save-the-world

The story type indicates the context of the branch and should be written in full and with lowercase letters:

feature
chore
bug
release
The story description is a summary about the purpose of the branch.It is delimited with hyphen (-). For example, travis-ci-setup