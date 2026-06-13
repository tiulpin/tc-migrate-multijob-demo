# tc-migrate-multijob-demo

Two-job Go pipeline (`build` → `test` via `needs:`) with `actions/upload-artifact`, used to exercise `teamcity migrate`'s cross-job dependency (`needs:` → `dependencies:`) and artifact (`upload-artifact` → `files-publication`) handling.
