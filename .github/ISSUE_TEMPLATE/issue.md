---
name: Issue
about: Report a problem or ask for a feature
labels: waiting-for-triage
---

#### Problem

...

#### Steps to replicate

Provide example config (`windows_eventlog2` or `windows_eventlog`, and the channels you read)

#### Expected Behavior or What you need to ask

...

#### Using Fluentd and Windows EventLog plugin versions

* Windows version
* Windows service, command prompt or Windows container?
* Fluentd version
  * paste result of ``fluentd --version``
* Dependent gem versions, including `winevt_c`
  * paste boot log of fluentd
  * paste result of ``fluent-gem list`` or your Gemfile.lock
