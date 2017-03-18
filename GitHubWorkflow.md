```rst
===========#### [[GitHub]] Workflow===========

This page aims to outline various elements of the committers' workflow with PRs submitted to https://github.com/buildbot/buildbot/pulls

.. contents:: On this page
   :local:

Labels
======
Next steps
----------

``please review``
    A committer is not certain that her understanding of the area is good enough and welcomes other committers to review the change.

``merge me``
    A committer is happy with the change, however she'd prefer another committer (who'd be comfortable with this particular area) to review the change and merge it if there are no issues.

    .. note::

       Originally it was created to hint `@djmitche <https://github.com/djmitche>`_ that it's time to merge this PR.

``needs tests`` ``needs docs`` ``needs relnotes``
    The corresponding work is required for this PR to be accepted.

    .. note::

       Some *minor* changes can be accepted without tests, documentation or release notes.

``needs work``
    A committer expects [some] comments to be addressed.

``needs rebase``
    The PR can't be merged as there are conflicts.

``needs reply``
    The PR **looks** OK, however, there are parts that need clarification.

``nine-first``
    The PR is submitted against the maintenance branch (`eight`), the change brings in useful improvements and, while it can be accepted, it will not since:
    
    * the maintenance branch is about to hit end-of-life
    * porting to the `master` branch requires extra effort due to API changes
    * the maintenance branch maintainer (|mbranch-maintainer|_) or another committer thinks it's the best to get the changes in `master` first

``port-to-eight``
    The PR seems to be useful for the |mbranch| as well and serves as an indicator for |mbranch-maintainer|_ (others are welcome!) that this needs to be looked at and ported.

    .. note::

       Once the port is done, the label **must** be removed from the original PR.

Targets
-------

``eight``
    This is the only defined target: practically it's an indication for |mbranch-maintainer|_ needs to see if this is going to be integrated to the |mbranch|.

Intention
---------

``stalled``
    Unlike other "intentions", this label indicates that while certain work was requested, the PR's author did not follow it up for 15 days.
    The PR will be closed in 15 days after this label was applied.

``Do Not Merge``
    This PR is a work in progress and, while the checks might be successful, the author does not want it be merged.

``RFC``
    This PR is a "reqiest for comments", that's it: the main points (hopefully expresses in the PR description) need comments.
    No further action is required.

``To Reject?``
    This PR was found by one of the committers to contradict ideas/goals/etc.
    The reason must be clearly stated in a comment.
    It takes another committer to agree with the reasoning and close the PR.

.. |mbranch| replace:: maintenance branch (`eight`)

.. |mbranch-maintainer| replace:: @sa2ajj
.. _mbranch-maintainer: https://github.com/sa2ajj

```
