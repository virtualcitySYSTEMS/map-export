# v2.1.9

- Fixes an issue where the current oblique image could be downloaded from oblique collections that are not configured for export.
- Fixes the oblique resolution field in the config editor showing `0` instead of being empty when no resolution is set.
- Fixes the help of the data source step showing the configured `title` of GeoJSON data sources as name. The name now always comes from the i18n key `export.dataSources.geojson`, like for city model and oblique, so it can be changed via i18n. The description can still be set with the GeoJSON `help` option.
- The default GeoJSON `title` is no longer written into the plugin config, so it is not serialized or shown as raw i18n key in the config editor.
- Adds a help text field for GeoJSON data sources to the config editor.
- Title and base URL of GeoJSON data sources are no longer required in the config editor, as documented in the README.
- Shows an error if the current oblique image cannot be downloaded because the map does not show the configured oblique collection.
- Fixes the selected terrain texture being reset to the first layer when navigating back to the settings step or resetting the settings.
- Fixes configured `terrainAppearanceOptions` not being offered for selection as terrain texture.
- Data sources with a configured `title` show the name of their type (e.g. "Static data") as subtitle in the data source selection, so they can be matched to their line in the help.

# v2.1.8

- Fixes an issue where exports started from the context menu could fail with an “invalid inputs” validation error.

# v2.1.7

- Fixes the `SELECTION` FME export query parameter so it is always set correctly for both area and object selection exports

# v2.1.6

- Fixes a bug where configs using removed export formats (VRML, FMEAR) would fail validation

# v2.1.5

- Removes no longer supported export formats: 'VRML' and 'FMEAR'

# v2.1.4

- Fixes an issue where the configuration could destroy the plugin, if not set correctly.

# v2.1.3

- Adapt UI texts for exporting materials, for a clearer UX
- Add missing configuration options to the readme file: `exportFormatConfigurable`, `lodConfigurable` and `thematicClassConfigurable`

# v2.1.2

- Added internal Package release
- Audit fix

# v2.1.1

- Added new config options: `exportFormatConfigurable`, `lodConfigurable` and `thematicClassConfigurable` allowing to present the parameters of the export and therefore not offering the choice to the final user
- Fixed a bug where export would fail when Planning features have no style defined

# v2.1.0

- Add new Area Selection option: file import
- Auto select Data selection mode when only one is available

# v2.0.9

- Fixed a bug where area selection would be wrongly invalid

# v2.0.8

- Update plugin code to TypeScript
- Fixed an issue where VC Plannings version 7.0 would not be exportable

# v2.0.7

- Fix a bug in ConfigEditor, where defaults value would not be updated, leading to an invalid configuration

# v2.0.6

- Made `fmeSecurityToken` optional in the plugin's config
- Fix a bug, where the `hiddenObjects` array would be empty
- Adds `dataProjection` option to config editor

# v2.0.5

- Fix a bug, where the CRS selector would not show up when required

# v2.0.4

- Fix a bug, where configuring export of multiple Oblique sources would block their export.
- Fix a bug, where a GeoJSON export would fail when no terms of use are configured.
- Fix a bug, where enabling local coordinates for a city model export would then block any CRS selection.

# v2.0.3

- Fix a bug, where polygon query param was only added for `exportScene: true`.

# v2.0.2

- Fix a bug in the editor where configuration was incorrectly saved
- Improve UX by stepping back to geometry selection when selection is invalid

# v2.0.1

- Fix select field item titles and oblique progess bar
- Fix issues with input rules in the Editor

# v2.0.0

- Updates @vcmap/core and @vcmap/ui to 6.x

# v1.0.15

- Fixes a bug in the plugin config editor, where changing the max area was not possible

# v1.0.14

- Fixes a bug where the highlight color was lost when the feature was already selected by the feature info tool.

# v1.0.13

- fix exportName Rule
- fixes a bug where using the cityObject selection method would make the map slow.

# v1.0.12

- add additional Parameter to sent to FME Workbench
- either exportName or Email is mandatory (for use in Servers)

# v1.0.11

- fix bug if the plugin is configured with only one crs
- fix dataProjection bug, that appeared when doing area selection
- remove crs text input

# v1.0.8

- add config editor
- add info url

# v1.0.6

- Updated Dependencies
- Use VcsToolButton

# v1.0.5

- change buttons to VcsFormButton

# v1.0.4

- fix object selection disabled

# v1.0.3

- add i18n for step reset buttons
- use download helper of @vcmap/ui project
- validate email
- change default format to citygml
- no form reset on submit
- preselect selection type, if only one is available
- info about supported 3D objects layer in object selection

# v0.1.0

Document features and fixes
