Here are some "known to work by this project" plugin and features on *some* platforms.

NOTE: They are listed for those who wants to try out uapmd without hard attempts. **We do not need your reports to add non-working stuff (maybe even working stuff)**. In particular, the list is for OSS plugins that everyone has access.

| plugin | format | platform | UMP | AllCtrlList | ProgramList | Notes |
|-|-|-|-|-|-|-|
| [Dexed](https://github.com/asb2m10/dexed) | AU,VST3,CLAP | 🐧🍎🪟 | ✅ | ✅ | (✅) | their clap_juce_extensions does not support presets |
| [AudiblePlanets](https://github.com/gregrecco67/AudiblePlanets) | AU,LV2,VST3 | 🍎🐧 | ✅ | ✅ | ✅ | |
| [BYOD](https://github.com/Chowdhury-DSP/BYOD) | AU,CLAP,VST3 | 🍎 | ✅ | ✅ | ✅ | useful for testing dynamic parameter list |
| [sfizz](https://github.com/sfztools/sfizz-ui) | AU,LV2,VST3 | 🐧🍎 | ✅ | ✅ | N/A | |
| [RipplerX](https://github.com/tiagolr/ripplerx) | AU,LV2,VST3 | 🐧🍎🪟 | ✅ | ✅ |  ✅ | |
| [Six Sines](https://github.com/baconpaul/six-sines) | AU,CLAP,VST3 | 🐧🍎🪟 | ✅ | ✅ |  (✅) | CLAP presets can be tested only with some source tweaks |
| [Surge XT](https://github.com/surge-synthesizer/surge) | AU,CLAP,VST3 | 🐧🍎🪟 | ✅ | ✅ | N/A | |
| [OctaSine](https://github.com/greatest-ape/OctaSine) | CLAP | 🐧🍎 | ✅ | ✅ | N/A | |
| [Vaporizer2](https://github.com/VASTDynamics/Vaporizer2) | AU,CLAP,LV2,VST3 | 🐧🍎 | ✅ | ✅ | N/A | needs some build tweaks to bring in non-VST3 formats |

## Commercial plugins that are tested often

| plugin | format | platform | UMP | AllCtrlList | ProgramList | Notes |
|-|-|-|-|-|-|-|
| Vital | AU,CLAP,VST3 | 🐧🍎🪟 | ✅ | ✅ | N/A | good for testing OpenGL-based UI |
| Serum 2, Serum 2 FX | AU,VST3 | 🍎🪟 | ✅ | ✅ | N/A | |
| Collective | AU,VST3 | 🐧🍎🪟 | ✅ | ✅ | N/A | |
| FM8 | AU,VST3 | 🍎🪟 | ✅ | ✅ | N/A | when we test Native Instruments |
| Kontakt 8 | AU,VST3 | 🍎🪟 | ✅ | ✅ | N/A | when we test multi-out plugin |
| Mela, Mela FX | AU | 🍎 | ✅ | ✅ | ✅ | the primary plugin when we test AUv3 |
| OTT | AU,VST3 | 🍎🪟 | ✅ | ✅ | N/A | when we test multiple effect instances of the same plugin |
| Zebralette3 | AU,CLAP,VST3 | 🍎🪟 | ✅ | ✅ | N/A | mostly for testing commercial CLAP plugin<br />Their CLAP version has a bug that two audio port configs return id as `0`, resulting in "only left channel works" |
| Sforzando | AU,CLAP,VST3 | 🍎(🐧🪟?) | ✅ | ✅ | ✅* | only CLAP version supports presets |

## KnownToNotWork

UAPMD is still under heavy development and those unlisted plugins are also often not working. We welcome information on plugins that fails to instantiate or fails to show GUI. Other "feature X and Y not working" report are not much yet - there are many missing features.

| plugin | format | platform | What | Notes |
|-|-|-|-|-|
| yoshimi | LV2 | 🐧 | UI | it is likely invalid. JUCE fails too. QTractor does not even recognize. |
| Sfizioso Player | VST3 | 🐧 | UI | works fine on 🍎 |