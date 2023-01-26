**Development Instructions**
1. Branch from resstock develop (test-branch)
2. Branch from buildstockbatch develop (test-branch)
    * Backward incompatible workflow generator changes should be captured in separate workflow generator files (so as to preserve older workflow generators)
3. Point test-branch config to buildstockbatch@test-branch
4. Ensure resstock CI tests are passing
5. Merge buildstockbatch test-branch
6. Release buildstockbatch develop (test-release)
7. Point resstock test-branch config to new buildstockbatch@test-release
8. Merge resstock test-branch

This solves the issue of using an out-of-date resstock that is no longer compatible with buildstockbatch develop.
Any out-of-date resstock version points to a specific release of buildstockbatch.