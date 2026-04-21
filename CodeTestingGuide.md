# Code Testing Guide
In short all code changes require testing before being adopted in the tree and eventually deployed on production systems.
We have automatic CI and sanity checking with various linters integrated in the general development flow using pull requests as described in [project contribution](ProjectContribution). This is the absolute minimum for qualifying code to be merged. 

## Core Code Paths
When changes are made to central code paths or services e.g. in core modules or scripts they **must** also be tested in a running dev/test deployment first. This is important to weed out any serious regressions before merging and production where they get increasingly expensive to address.

Changes mandating more thorough testing include but are not limited to the following modules/scripts:
 * `mig/shared/base.py`
 * `mig/shared/cgiscriptstub.py`
 * `mig/shared/configuration.py`
 * `mig/shared/fileio.py`
 * `mig/shared/functional.py`
 * `mig/shared/init.py`
 * `mig/shared/output.py`
 * `mig/shared/pwcrypto.py`
 * `mig/shared/useradm.py`
 * `mig/shared/functionality/*.py`
 * `mig/wsgi-bin/migwsgi.py`
 * `mig/server/grid_*.py`
 * `sbin/*.py`

The same applies for the authentication-related PAM/NSS and C-extension modules in:
 * `mig/src/libpam-mig/*`
 * `mig/src/libnss-mig/*`
 * `mig/src/include/auth/*`

Addition of new stand-alone functions to said modules _may_ be acceptable with limited testing, but that should always be agreed with the maintainers if so. We have also added the _battle-tested_ label to help reviewers quickly identify whether such testing was already done. The _WiP_ label similarly may be useful to differentiate between merge candidates and work-in-progress during reviews.

## Unit Testing
New code should generally also come with basic unit tests as described on [automated testing](AutomatedTesting) to exercise and verify the code correctness. These unit tests are also run as part of the automatic CI mentioned above.
Changes only done to add or extend existing unit tests are allowed for merging without the strict dev/test deployment mentioned above. Similarly changes to pure client-side code and non-production helpers may qualify for that exception, but associated unit tests should still at least be considered.

## Testing in Deployment
Thoroughly testing code in deployment typically means deploying the changes on a dev/test site and making sure they achieve that purpose of the change and don't break existing flows. For changes related to web pages one can use e.g. the [web screen shooter](WebScreenShooter) to help verify that the central pages are still rendered correctly. For services a first step is to verify that they still run at all and don't report new errors in the logs. For changes to network facing services like SFTP one must also verify common access remains functional and safe.
Testing should generally cover all relevant configuration combinations that the changes potentially affect. The project maintainers are available for discussing the details if it isn't obvious exactly what to test and how.
