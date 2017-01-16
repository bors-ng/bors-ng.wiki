# How do I set up my repo so that bors will work right?

* bors needs to be able to force-push to the "staging" and "staging.tmp" branches. It doesn't need to be able to force-push to master, since what it merges into master should always be based on the commit master already has.

* Your CI systems need to be running on the "staging" branch. It should not be running on "staging.tmp" (it won't break anything, but it is a waste). You can run it on every PR if you want, but that's up to you.

* Your CI system needs to report success and failure as GitHub Commit Statuses. We're not against having other methods; we just chose this one because it's the closest we knew of to a single, universal way to integrate with a variety of CI systems.

* The bors integration needs to be enabled on your GitHub repo, and it shouldn't be prevented from pushing to master.

* There needs to be a "bors.toml" file in your repo. That file will specify a list of statuses to gate on, like this one:

```toml
status = [ "continuous-integration/travis-ci/push", "continuous-integration/appveyor/branch" ]
```

Bors will read the bors.toml file from staging after performing the merge, so you can (and should) test every change to bors.toml using bors. It'll reject the commit if there's a syntax error.

* The list of reviewers is set up from the <a href="https://bors-ng.herokuapp.com/">bors dashboard</a>.

# What do the tags in the issue tracker mean?

## E: entry-level issues

If you want to get started hacking on Bors-NG, these are the issues to pick up. Whoever filed it knows how to fix it (they might've even already done it), and is willing to guide someone else through it. If you're working on it, and have a question, ask please. We want to help.

* [E-easy]: Good first bugs. The filer should already know how to fix it; they may even have already fixed it in a private branch. Whichever it is, the point of working on a bug like this is to learn how to edit, deploy, and test an instance of bors-ng, and to file the pull request, get it reviewed, and merged. E-easy issues should be things that actually need done, but nothing is too easy for E-easy.
* [E-medium]: This tag exists to provide a gradual path from "fixing typos and minor appearance glitches" to "taking an active role in the ongoing development in bors-ng." E-medium changes should be "good second bugs," meaning they require the contributor to learn how stuff works under the hood. As before, the filer should know how to fix it.
* [E-hard]: The filer should have an idea about how it should be fixed, but an E-hard issue should require the contributor to know how bors-ng works.

[E-easy]: https://github.com/bors-ng/bors-ng/labels/E-easy
[E-medium]: https://github.com/bors-ng/bors-ng/labels/E-medium
[E-hard]: https://github.com/bors-ng/bors-ng/labels/E-hard

## C: closure mechanics

C-tags describe the current state of the issue.

* [C-assigned]: A contributor, who does not have write access to the repo itself, is working on the issue. This is not needed if it's assigned within GitHub itself (but that's not always possible, unfortunately).
* [C-blocked-on-external]: Something else needs to change before this issue can be completed.
* [C-has-pr]: There exists an open pull request for this issue.

[C-assigned]: https://github.com/bors-ng/bors-ng/labels/C-assigned
[C-blocked-on-external]: https://github.com/bors-ng/bors-ng/labels/C-blocked-on-external
[C-has-pr]: https://github.com/bors-ng/bors-ng/labels/C-has-pr

## I: issue description

I-tags describe the kind of issue.

* [I-crash]: Internal server error, etc.
* [I-unsound]: bors-ng is merging pull requests that break master!
* [I-ux]: Human factor failures.
* [I-enhancement]: Features that would be nice to have.
* [I-perf]: Always too slow.

[I-crash]: https://github.com/bors-ng/bors-ng/labels/I-crash
[I-unsound]: https://github.com/bors-ng/bors-ng/labels/I-unsound
[I-ux]: https://github.com/bors-ng/bors-ng/labels/I-ux
[I-enhancement]: https://github.com/bors-ng/bors-ng/labels/I-enhancement
[I-perf]: https://github.com/bors-ng/bors-ng/labels/I-perf

## L: language

The primary programming language this will need to be implemented in. If none is specified, it's Elixir.

## S: pull request status

This is the only type of tag that is added to pull requests.

* S-do-not-merge-yet: Do not merge this pull request.