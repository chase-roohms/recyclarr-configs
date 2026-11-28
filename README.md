# recyclarr-configs
Collection of my recyclarr config files

## Sonarr release profiles

Sonarr rejects releases labeled with audio description across all series and indexers. The rule matches titles such as `with.Audio.Description`, `Audio-Described`, and `Descriptive Audio`. Recyclarr manages the quality profiles separately.

To restore this rule on a fresh Sonarr 5 instance, POST the [release profile](sonarr/block-audio-description.json) to `/api/v5/releaseprofile`. In the UI, the rule lives under **Settings → Profiles → Release Profiles → Block audio description**. The **Must Not Contain** expression applies to every indexer when the indexer selection is empty.
