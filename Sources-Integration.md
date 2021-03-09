# How do I create "sources"?

cloudigrade v2 relies on the Insights platform to have created sources to feed into cloudigrade's cloud account creation and deletion. To create a source in the Insights UI, try the following pages:

- production:
  - https://cloud.redhat.com/settings/sources
  - https://cloud.redhat.com/beta/settings/sources
- stage:
  - https://cloud.stage.redhat.com/settings/sources
- qa:
  - https://qa.cloud.redhat.com/settings/sources
  - https://qa.cloud.redhat.com/beta/settings/sources
- ci and review:
  - https://ci.cloud.redhat.com/settings/sources
  - https://ci.cloud.redhat.com/beta/settings/sources

Alternatively, you may interact directly with `sources-api` if you have also access to it. For a recent demonstration of that interaction, see https://asciinema.org/a/313796 (starting around 00:14).