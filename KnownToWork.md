Here are some "known to work by this project" plugin and features on *some* platforms.

NOTE: They are listed for those who wants to try out uapmd without hard attempts. **We do not need your reports to add non-working stuff (maybe even working stuff)**. In particular, the list is for OSS plugins that everyone has access.

| plugin | format | platform | UMP | AllCtrlList | ProgramList | Notes |
|-|-|-|-|-|-|-|
| [Dexed](https://github.com/asb2m10/dexed) | AU,VST3 | 🍎 | ✅ | ✅ | ✅ | |
| [Dexed](https://github.com/asb2m10/dexed) | CLAP | 🍎🐧 | ✅ | ✅ | N/A | their clap_juce_extensions does not support presets |
| [AudiblePlanets](https://github.com/gregrecco67/AudiblePlanets) | AU,LV2,VST3 | 🍎🐧 | ✅ | ✅ | ✅ | |
| [BYOD](https://github.com/Chowdhury-DSP/BYOD) | AU | 🍎 | ✅ | ✅ | ✅ |  |
| [sfizz](https://github.com/sfztools/sfizz-ui) | AU | 🍎🐧 | ✅ | ✅ | N/A | |
| [RipplerX](https://github.com/tiagolr/ripplerx) | AU,LV2,VST3 | 🍎🐧 | ✅ | ✅ |  ✅ | |
| [Six Sines](https://github.com/baconpaul/six-sines) | AU,CLAP,VST3 | 🍎🐧 | ✅ | ✅ |  (✅) | CLAP presets can be tested only with some source tweaks |
| [Surge XT](https://github.com/surge-synthesizer/surge) | AU,CLAP,~VST3~ | 🍎🐧 | ✅ | ✅ | N/A | https://github.com/atsushieno/uapmd/issues/18 |
| [OctaSine](https://github.com/greatest-ape/OctaSine) | CLAP | 🍎🐧 | ✅ | ✅ | N/A | |
| [Vaporizer2](https://github.com/VASTDynamics/Vaporizer2) | AU,CLAP,LV2,VST3 | 🍎🐧 | ✅ | ✅ | N/A | needs some build tweaks to bring in non-VST3 formats |

## Commercial plugins that are tested often

| plugin | format | platform | UMP | AllCtrlList | ProgramList | Notes |
|-|-|-|-|-|-|-|
| Vital | AU,CLAP,VST3 | 🍎🐧 | ✅ | ✅ | N/A | good for testing OpenGL-based UI |
| Serum 2, Serum 2 FX | AU,VST3 | 🍎 | ✅ | ✅ | N/A | |
| Collective | AU,VST3 | 🍎 | ✅ | ✅ | N/A | |
| FM8 | AU,VST3 | 🍎 | ✅ | ✅ | N/A | when we test Native Instruments |
| Mela, Mela FX | AU | 🍎 | ✅ | ✅ | ✅ | the primary plugin when we test AUv3 |
| OTT | AU,VST3 | 🍎 | ✅ | ✅ | N/A | when we test multiple effect instances of the same plugin |
| Zebralette3 | AU,CLAP,VST3 | 🍎 | ✅ | ✅ | N/A | mostly for testing commercial CLAP plugin |

## KnownToNotWork

UAPMD is still under heavy development and those unlisted plugins are also often not working. We welcome information on plugins that fails to instantiate or fails to show GUI. Other "feature X and Y not working" report are not much yet - there are many missing features.

| plugin | format | platform | What | Notes |
|-|-|-|-|-|
| Absynth 5 | AU | 🍎 | instantiation | no crash |
| Kontakt 6/7/8 | AU | 🍎 | UI |  |
| KORG M1 | VST3 | 🍎 | instantiation | AU version works / [#13](https://github.com/atsushieno/uapmd/issues/13) |
| Vienna Ensemble | VST3 | 🍎 | instantiation | AU version works / [#13](https://github.com/atsushieno/uapmd/issues/13) |
| yoshimi | LV2 | 🐧 | UI | |