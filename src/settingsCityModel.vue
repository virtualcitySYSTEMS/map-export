<template>
  <v-container class="pa-0">
    <!-- main settings -->
    <v-row
      v-for="(mainSetting, name) in mainSettingsSetup"
      :key="name"
      no-gutters
    >
      <v-col class="pa-0" cols="6">
        <VcsLabel :html-for="name + 'Select'">
          {{ $st(mainSetting!.i18n) }}
        </VcsLabel>
      </v-col>
      <v-col class="pa-0" cols="6">
        <VcsSelect
          :id="name + 'Select'"
          v-model="
            settingsState[
              mainSetting!.stateName as keyof SettingsCityModelState
            ]
          "
          :items="mainSetting!.items"
          :multiple="mainSetting!.multiple"
          :rules="[
            (v: string) =>
              !!v.length || $t('export.validation.selectFieldMultiple'),
          ]"
        />
      </v-col>
    </v-row>
    <!-- settings that depend on the selected formats -->
    <div v-for="(formatSetting, name) in formatSettingsSetup" :key="name">
      <v-row no-gutters>
        <v-col class="pa-0">
          <VcsCheckbox
            v-model="
              settingsState[
                formatSetting.stateName as keyof SettingsCityModelState
              ]
            "
            :label="formatSetting.i18n"
          />
        </v-col>
      </v-row>
      <template
        v-if="
          settingsState[formatSetting.stateName as keyof SettingsCityModelState]
        "
      >
        <v-row
          v-for="selectField in ('selectFields' in formatSetting
            ? formatSetting.selectFields
            : []) || []"
          :key="selectField.name"
          no-gutter
          class="ma-0 pl-6"
        >
          <v-col class="pa-0" cols="6">
            <VcsLabel :html-for="selectField.name + 'Select'">
              {{ $st(selectField.i18n) }}
            </VcsLabel>
          </v-col>
          <v-col class="pa-0" cols="6">
            <VcsSelect
              :id="selectField.name + 'Select'"
              v-model="
                settingsState[
                  selectField.stateName as keyof SettingsCityModelState
                ]
              "
              :items="selectField.items"
            />
          </v-col>
        </v-row>
      </template>
    </div>

    <v-row v-if="showHeightMode" no-gutters>
      <v-col class="pa-0" cols="6">
        <VcsLabel html-for="height-mode-select">
          {{ $t('export.settingsCityModel.heightMode') }}
        </VcsLabel>
      </v-col>
      <v-col class="pa-0" cols="6">
        <VcsSelect
          id="height-mode-select"
          v-model="settingsState.selectedHeightMode"
          :items="[
            {
              value: 'absolute',
              title: $t('export.settingsCityModel.absolute'),
            },
            {
              value: 'ellipsoid',
              title: $t('export.settingsCityModel.ellipsoid'),
            },
          ]"
        />
      </v-col>
    </v-row>
    <v-row v-if="showCrsInput" no-gutters>
      <v-col class="pa-0" cols="6">
        <VcsLabel html-for="crs-input">
          {{ $t('export.settingsCityModel.coordinateSystem') }}
        </VcsLabel>
      </v-col>
      <v-col class="pa-0" cols="6">
        <VcsSelect
          id="crs-input"
          v-model="settingsState.selectedCrs"
          :items="setup.crs"
        />
      </v-col>
    </v-row>
    <v-row v-if="buttonShow" no-gutters>
      <v-col cols="12" class="px-1 d-flex flex-row-reverse">
        <VcsFormButton :disabled="buttonDisabled" @click="$emit('continue')">
          {{ $t('export.continue') }}
        </VcsFormButton>
      </v-col>
    </v-row>
  </v-container>
</template>

<script lang="ts">
  import { TMSLayer, WMSLayer } from '@vcmap/core';
  import { VContainer, VRow, VCol } from 'vuetify/components';
  import type { VcsUiApp } from '@vcmap/ui';
  import {
    VcsLabel,
    VcsSelect,
    VcsCheckbox,
    VcsFormButton,
    useProxiedComplexModel,
  } from '@vcmap/ui';
  import type { PropType, Ref } from 'vue';
  import { computed, defineComponent, inject, onBeforeMount, watch } from 'vue';
  import { exportFormats, mapThematicClasses } from './configManager.js';
  import type {
    AlteredSettingsCityModelOutput,
    SettingsCityModelSetup,
    SettingsCityModelState,
  } from './configManager.js';

  /**
   * @description Component with the settings for the city model export.
   * @vue-prop {import("./configManager.js").SettingsCityModelSetup} setup - The initial values and configurations.
   * @vue-prop {import("./configManager.js").SettingsCityModelState} value - The settings state.
   * @vue-prop {boolean} buttonDisabled - If the continue button is disabled or not.
   * @vue-prop {boolean} [buttonShow=true] - If the continue button is shown or not.
   */
  export default defineComponent({
    name: 'SettingsCityModel',
    components: {
      VContainer,
      VRow,
      VCol,
      VcsLabel,
      VcsSelect,
      VcsCheckbox,
      VcsFormButton,
    },
    props: {
      modelValue: {
        type: Object as PropType<SettingsCityModelState>,
        required: true,
      },
      setup: {
        type: Object as PropType<
          SettingsCityModelSetup & AlteredSettingsCityModelOutput
        >,
        required: true,
      },
      buttonDisabled: {
        type: Boolean,
        required: true,
      },
      buttonShow: {
        type: Boolean,
        default: true,
      },
    },
    emits: ['continue', 'update:modelValue'],
    setup(props, { emit }) {
      /** State object of the city model export settings. */
      const settingsState: Ref<SettingsCityModelState> = useProxiedComplexModel(
        props,
        'modelValue',
        emit,
      );

      /** Setup for the main settings. */
      const mainSettingsSetup = {
        ...(props.setup.exportFormatConfigurable && {
          exportFormat: {
            items: props.setup.exportFormatList,
            i18n: 'export.settingsCityModel.exportFormat',
            multiple: true,
            stateName: 'selectedExportFormats',
          },
        }),
        ...(props.setup.lodConfigurable && {
          lod: {
            items: props.setup.lodList,
            i18n: 'export.settingsCityModel.lod',
            multiple: false,
            stateName: 'selectedLod',
          },
        }),
        ...(props.setup.thematicClassConfigurable && {
          thematicClassList: {
            items: mapThematicClasses(props.setup.thematicClassList),
            i18n: 'export.settingsCityModel.thematicClasses',
            multiple: true,
            stateName: 'selectedThematicClasses',
          },
        }),
      };

      const app = inject('vcsApp') as VcsUiApp;

      /**
       * Names of the imagery layers selectable as terrain texture: the TMS and WMS layers of the app, restricted to
       * the configured terrainAppearanceOptions if there are any. Configured names without a matching layer are left
       * out, because the export fails for a selected layer that does not exist.
       */
      const terrainAppearanceLayerNames: string[] = ((): string[] => {
        const configuredNames = Object.keys(
          props.setup.terrainAppearanceOptions ?? {},
        );
        const imageryLayerNames = [...app.layers]
          .filter(
            (layer) => layer instanceof TMSLayer || layer instanceof WMSLayer,
          )
          .map((layer) => layer.name);
        if (configuredNames.length > 0) {
          return configuredNames.filter((layerName) =>
            imageryLayerNames.includes(layerName),
          );
        }
        return imageryLayerNames;
      })();

      /**
       * Keeps a selected terrain texture layer that is still available, otherwise selects the first available one
       * (or none). Keeping it lets the selection survive remounting the component, which happens each time the
       * settings step is opened again.
       */
      function ensureTerrainAppearanceLayer(): void {
        const selected = settingsState.value.selectedTerrainAppearanceLayer;
        if (selected && terrainAppearanceLayerNames.includes(selected)) {
          return;
        }
        const firstAvailable = terrainAppearanceLayerNames[0] ?? null;
        if (selected !== firstAvailable) {
          settingsState.value.selectedTerrainAppearanceLayer = firstAvailable;
        }
      }

      onBeforeMount(ensureTerrainAppearanceLayer);
      // the reset action of the settings step sets the selection back to null
      watch(
        () => settingsState.value.selectedTerrainAppearanceLayer,
        ensureTerrainAppearanceLayer,
      );

      /** Setup for the settings that depend on the selected export format. */
      const formatSettingsSetup = computed(() => {
        const settings = {
          showTerrainExport: {
            render:
              props.setup.allowTerrainExport &&
              settingsState.value.selectedExportFormats.some(
                (formatType) => formatType !== '2D Shape',
              ),
            i18n: 'export.settingsCityModel.terrainExport',
            stateName: 'terrainExport',
          },
          showAddGenericAttr: {
            render:
              props.setup.allowAddGenericAttrs &&
              settingsState.value.selectedExportFormats.some(
                (formatType) => exportFormats[formatType].genericAttributes,
              ),
            i18n: 'export.settingsCityModel.genericAttrs',
            stateName: 'genericAttributes',
          },
          showTextureExport: {
            render:
              props.setup.allowTextureExport &&
              settingsState.value.selectedExportFormats.some(
                (formatType) => exportFormats[formatType].texture,
              ),
            i18n: 'export.settingsCityModel.textureExport',
            stateName: 'textureExport',
            selectFields: [
              {
                name: 'appearanceThemeOptions',
                render: props.setup.appearanceThemeList.length > 0,
                i18n: 'export.settingsCityModel.appearanceTheme',
                items: props.setup.appearanceThemeList,
                stateName: 'selectedAppearanceTheme',
              },
              {
                name: 'terrainAppearanceOptions',
                render:
                  terrainAppearanceLayerNames.length > 0 &&
                  settingsState.value.terrainExport,
                i18n: 'export.settingsCityModel.terrainTexture',
                items: terrainAppearanceLayerNames,
                stateName: 'selectedTerrainAppearanceLayer',
              },
            ],
          },
          showUseLocalCoors: {
            render: settingsState.value.selectedExportFormats.some(
              (formatType) => exportFormats[formatType].localCoordinates,
            ),
            i18n: 'export.settingsCityModel.localCoordinates',
            stateName: 'localCoordinates',
          },
          // TODO: replace by setup prop
          showTiledExport: {
            render: props.setup.allowTiledExport,
            i18n: 'export.settingsCityModel.tiledExport',
            stateName: 'tiledExport',
          },
        };
        // remove all format specific settings that should not be rendered.
        (Object.keys(settings) as (keyof typeof settings)[])
          .filter((key) => !settings[key].render)
          .forEach((falsyKey) => delete settings[falsyKey]);
        // remove all select fields of a format specific setting that are empty or should not be rendered.
        (Object.keys(settings) as (keyof typeof settings)[])
          .filter((key) =>
            Object.prototype.hasOwnProperty.call(settings[key], 'selectFields'),
          )
          .forEach((key) => {
            const setting = settings[key] as {
              selectFields?: { render: boolean }[];
            };
            if ('selectFields' in setting) {
              const filteredFields = setting.selectFields?.filter(
                (selectField) => selectField.render,
              );
              if (filteredFields?.length === 0) {
                delete setting.selectFields;
              } else {
                setting.selectFields = filteredFields;
              }
            }
          });

        return settings;
      });

      /** If heightmode should be displayed. */
      const showHeightMode = computed(() => {
        return (
          !settingsState.value.terrainExport &&
          props.setup.allowHeightMode &&
          settingsState.value.selectedExportFormats.some(
            (formatType) => exportFormats[formatType].heightMode,
          )
        );
      });

      /** Manages crs input options. */
      const showCrsInput = computed(
        () =>
          Array.isArray(props.setup.crs) &&
          settingsState.value.selectedExportFormats.some(
            (formatType) => !exportFormats[formatType].localCoordinates,
          ),
      );

      return {
        settingsState,
        mainSettingsSetup,
        formatSettingsSetup,
        showHeightMode,
        showCrsInput,
      };
    },
  });
</script>

<style scoped></style>
