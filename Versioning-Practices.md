Our basic practice should follow the [versioning patterns of RubyGems](http://guides.rubygems.org/patterns/):

* Major: x.0.0
* Minor: 0.x.0
* Patch: 0.0.x

Version 1.0.0 shall be considered the initial release for production use.

## Post-release versions

Subsequent to a numbered x.x.x release, `.post` should be appended to the version number in the [develop branch](#branching).

## Release candidate versions

In certain circumstances it may be useful to create a "release candidate" release.  These releases should have a version suffix `.rcX`, where `X` is an integer starting with 1 for the first release candidate version.

## Branching

We generally follow the model described at http://nvie.com/posts/a-successful-git-branching-model/.  In particular, this means:

* `develop` is the current development branch
* `master` is the current production branch 

## Tagging

* Production releases must be tagged.  
* Pre- and post-releases should not normally be tagged.  
* Release candidates should be tagged.

## Dependencies

In this context, "dependencies" means gems explicitly required in the project Gemfile.

* Upgrade to existing dependencies: Patch-level release
* Addition of new dependencies: Minor release
