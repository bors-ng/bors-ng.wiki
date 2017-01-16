Here's some common problems that cause bors not to work:

* bors needs to be able to force-push to the "staging" and "staging.tmp" branches. It doesn't need to be able to force-push to "master", since what it merges into master should always be based on the commit master already has.

* Your CI systems need to be running on the "staging" branch. It should not be running on "staging.tmp" (it won't break anything, but it is a waste). You can run it on every PR if you want, but bors doesn't need you to do that.

* Your CI system needs to report success and failure as GitHub Commit Statuses. We're not against having other methods; we just chose this one because it's the closest thing we know of to a single, universal way to integrate with a variety of CI systems.

* The bors integration needs to be enabled on your GitHub repo, and it shouldn't be prevented from pushing to master.

* There needs to be a "bors.toml" file in your repo. That file will specify a list of statuses to gate on, like this one that uses Travis CI and AppVeyor (to test on Windows, Mac, and Linux):

```toml
status = [ "continuous-integration/travis-ci/push", "continuous-integration/appveyor/branch" ]
```

Bors will read the bors.toml file from staging after performing the merge, so you can (and should) test every change to bors.toml using bors. It'll reject the commit if there's a syntax error.

* The list of reviewers is set up from the <a href="https://bors-ng.herokuapp.com/">bors dashboard</a>.
