Depending on the time of reading this page Mockito 2.X is still in development, has published its first release candidate or has been released for quite a while. Nonetheless, you might have wondered: "Why is there no `2.0.0` artifact available for Mockito?"

**Quick note: the first release of Mockito 2.X is 2.1.0 and you can download this artifact from maven central.**

To answer this question, we need to go back a couple of months back. Back in [December 2014](https://github.com/mockito/mockito/commit/a7ba606944563adcdc631a2c04463a8124d26b02), a new version scheme was adopted to indicate Mockito 2.X beta has started. This version scheme was deemed to be semver compatible. For those unfamiliar with the term semver, http://semver.org/ has a thorough explanation. The official definition also states that
> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

The original contained version `2.0.0-beta` which is semver-compliant. So far so good.

## Continuous delivery and version tags

However, later continuous delivery was adopted to push build artifacts to maven central whenever a commit was added to master. That way beta testers could have easy access to the latest version and the feedback cycle was drastically shortened. Examples of quick feedback cycles are issues like #360, #335 and #237. All these issues pointed to specific beta versions which allowed us to trace down very quickly which pull request or commit was the culprit.

This process was automated by our custom built Continuous Delivery drone. You can view all source code of the drone in the [`buildSrc`](https://github.com/mockito/mockito/tree/master/buildSrc) and other [`gradle scripts`](https://github.com/mockito/mockito/tree/master/gradle). As a consequence one of the tasks of the drone is to automatically increment the version number for the new beta build.

The automatic version-incrementer was written and deployed. The next build that was pushed was `2.0.1-beta`. In retrospect, this build number was wrong. It is semver-compliant, that is still fine. However, `2.0.1-beta` indicates the beta version of the next patch version `2.0.0`. As a result of this new version, `2.0.1-beta` is considered newer `2.0.0`.

While this notion is seemingly innocent, we were now unable to publish Mockito `2.0.0`: maven and gradle with version ranges would fetch the very latest beta release instead of our official release! Moreover, maven-central indicated that while `2.0.0` was published later, it was superseded in various patch updates.

## Resolution

There were multiple workarounds to this problem. The first workaround we considered was unpublishing the beta releases of Mockito. However, the recent problems of such an invasive action with `left-pad` in the NPM ecosystem ([read more](http://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm)) made clear that this was not a feasible solution. Removing beta releases would break a lot of applications of end-users, which is unacceptable.

The second solution was to publish it anyways and describe the caveat clearly in our release notes and upgrade guide. While this is certainly possible, the issue of maven central indicating the incorrect latest version remains. Moreover, end-users might not read the notes or guide and download the incorrect version.

Lastly we considered skipping releasing Mockito `2.0.0` and instead jump to `2.1.0` immediately. This is the solution we chose. While this is certainly confusing at first, it does not break applications of end-users and fixes the issue with maven central.

## Conclusion

If you are employing continuous delivery and publishing beta builds, make sure to not increment the patch version. Instead, append the increment after the tag: `2.0.0-beta.15`. If you realized at this point you are using a problematic version scheme, do not remove the published artifacts. Look for a solution that is the least invasive to your end-users. This might differ from package-manager ecosystem and individual libraries/frameworks.

When you get the version scheme and continuous delivery correct, the benefits are very valuable. The feedback cycle is greatly shortened and debugging an issue can be done a lot quicker. End-users can easily bisect an issue by switching artifacts rather easily, instead of building source and using `git bisect`. This lowers the bar for end-users resulting in more and precise feedback.