## Maintainers
The only current official role for GitHub staff are the `Maintainers`. They share equal power. The `Maintainers` are
responsible for properly tagging new pull requests and issues, moderating comments in
pull requests/issues, and merging/closing pull requests.

### Maintainer List
* [Fox P McCloud](https://github.com/Fox-McCloud)
* [Crazy Lemon](https://github.com/Crazylemon64)
* [Ansari](https://github.com/variableundefined)

### Maintainer instructions
* Do not `self-merge`; this refers to the practice of opening a pull request, then
  merging it yourself. A different maintainer must review and merge your pull request, no
  matter how trivial. This is to ensure quality.
  * A subset of this instruction: Do not push directly to the repository, always make a
  pull request.
* Wait for the Travis CI build to complete. If it fails, the pull request may only be
 merged if there is a very good reason (example: fixing the Travis configuration).
* Pull requests labeled as bugfixes and refactors may be merged as soon as they are
 reviewed.
* The shortest waiting period for -any- feature or balancing altering pull request is 24
 hours, to allow other coders and the community time to discuss the proposed changes.
* If the discussion is active, or the change is controversial, the pull request is to be
 put on hold until a consensus is reached.
* To keep commit history easy to navigate for future contributors (e.g. Git Blame), squash merge 
is to be preferred to normal merge where suitable. Ensure that the squashed commit name is easy 
to understand and read. Modify it if needed.
