
1. Merge the ‘master’ branch into the ‘release’ branch.
1. On the release branch: update `pykusto/__init__.py` to contain the new version number (you can do this via the GitHub web interface).
1. From the GitHub project page go to “releases” > “Draft a new release”.
1. Change the target branch to ‘release’, and enter the version in the format “v#.#.#” both in the “Tag version” field and in the “Release title” field.
1. Write the release notes
1. Press “Publish release”. The version will be pushed to PyPi by the automated workflow.
