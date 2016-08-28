# Mockito 2.0 / 2.1

Mockito has not been at rest for past years, thanks to the Java community that helped the craft in this version.

## Improvements

TODO
Currently look at the issue / pull request tracker.
https://github.com/mockito/mockito/issues?q=milestone%3A2.0+is%3Aclosed

## Breaking changes with 1.x

TODO
Currently look at the issue / pull request tracker.
https://github.com/mockito/mockito/issues?utf8=%E2%9C%93&q=label%3A%221.*%20incompatible%22%20

## Under the hood

Mockito switched from CGLIB to the great ByteBuddy to make mocks. This change allows mockito to make better mocks (like copying the annotations of the mocked type). Globally switching to ByteBuddy fixed a number of issues we couldn't fix with CGLIB and improved mocks.

If you don't know the project go to https://github.com/raphw/byte-buddy, it has been coded by Rafael Winterhalter. He does spent a lot of time making bytecode manipulations easier. Thanks Rafael.

## Project activities

Tim Van Der Lippe set up a waffle, which is a board that connects to the GitHub issues / pull requests APIs and as such allows to track and organize activities on the project.

The page should be available here : https://waffle.io/mockito/mockito

## Team changes

The team has changed quite a bit and four developers have joined the project:

* Rafael Winterhalter
* Tim Van Der Lippe
* Marcin Grzejszczak
* Marcin Zajączkowski