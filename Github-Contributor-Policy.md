

## Introduction
This is the contribution guide for Paradise Station. These guidelines apply to
both new issues and new pull requests. If you are making a pull request, please refer to
the [Pull request](#pull-requests) section, and if you are making an issue report, please
refer to the [Issue Report](#issues) section, as well as the
[Issue Report Template](ISSUE_TEMPLATE.md).

# For Players looking to contribute

## Commenting
If you comment on an active pull request, or issue report, make sure your comment is
concise and to the point. Comments on issue reports or pull requests should be relevant
and friendly, not attacks on the author or adages about something minimally relevant.
If you believe an issue report is not a "bug", please report it to the Maintainers, or
point out specifically and concisely your reasoning in a comment on the issue report.

## Issues
The Issues section is not a place to request features, or ask for things to be changed
because you think they should be that way; The Issues section is specifically for
reporting bugs in the code. Refer to ISSUE_TEMPLATE for the exact format that your Issue
should be in.

#### Guidelines:
 * Issue reports should be as detailed as possible, and if applicable, should include
 instructions on how to reproduce the bug.

# For Coders looking to contribute

## Pull requests
Players are welcome to participate in the development of this fork and submit their own
pull requests. If the work you are submitting is a new feature, or affects balance, it is
strongly recommended you get approval/traction for it from our forums before starting the
actual development.

#### Guidelines:
 * Pull requests should be atomic; Make one commit for each distinct change, so if a part
 of a pull request needs to be removed/changed, you may simply modify that single commit.
 Due to limitations of the engine, this may not always be possible; but do try your best.

 * Document and explain your pull requests thoroughly. Failure to do so will delay a PR as
  we question why changes were made. This is especially important if you're porting a PR 
  from another codebase (i.e. TG) and divert from the original. Explaining with single
  comment on why you've made changes will help us review the PR faster and understand your
  decision making process.

 * Any pull request that include changes players can perceive must have a changelog, exceptions are refactors that have no gameplay changes and backend changes. This is to allow us to know when a PR is deployed 
 on the live server. Inline changelogs are supported through the format described 
 [here](https://github.com/ParadiseSS13/Paradise/pull/3291#issuecomment-172950466)
 and should be used rather than manually edited .yml file changelogs.

 * Pull requests should not have any merge commits except in the case of fixing merge
 conflicts for an existing pull request. New pull requests should not have any merge
 commits. Use `git rebase` or `git reset` to update your branches, not `git pull`.

 * Please explain why you are submitting the pull request, and how you think your change will be beneficial to the game. Failure to do so will be grounds for rejecting the PR.
 
 * If your pull request is not finished make sure it is at least testable in a live environment. Pull requests that do not at least meet this requirement may be closed at maintainer discretion. You may request a maintainer reopen the pull request when you're ready, or make a new one.

 * While we have no issue helping contributors (and especially new contributors) bring reasonably sized contributions up to standards via the pull request review process, larger contributions are expected to pass a higher bar of completeness and code quality *before* you open a pull request. Maintainers may close such pull requests that are deemed to be substantially flawed. You should take some time to discuss with maintainers or other contributors on how to improve the changes. 

#### Using Changelog
 * Tags used in changelog include add/rscadd, del/rscdel, fix/fixes, typo/spellcheck. 
 * Without specifying a name it will default to using your GitHub name. 
 Some examples
```
:cl:
add: The ability to change the color of wires
del: Deleted depreciated wire merging now handled in parent
fix: Moving wires now follows the user input instead of moving the stack
/:cl:
```
```
:cl: N3X15
typo: Fixes some misspelled words under Using Changelog
/:cl:
```

