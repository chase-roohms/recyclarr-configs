# recyclarr-configs
Collection of my recyclarr config files

## Sonarr release profiles

Sonarr rejects releases labeled with audio description across all series and indexers. The rule matches titles such as `with.Audio.Description`, `Audio-Described`, and `Descriptive Audio`. Recyclarr manages the quality profiles separately.

To restore this rule on a fresh Sonarr instance, open **Settings → Profiles → Release Profiles** and add an enabled profile named **Block audio description**. Copy the single `ignored` expression from the [release profile](sonarr/block-audio-description.json) into **Must Not Contain**, select all indexers, and leave the tags empty.
