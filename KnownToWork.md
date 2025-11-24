Here are some "known to work by this project" plugin and features on *some* platforms.

NOTE: They are listed for those who wants to try out uapmd without hard attempts. **We do not need your reports to add non-working stuff (maybe even working stuff)**. In particular, the list is for OSS plugins that everyone has access.

| plugin | format | platform | UMP | AllCtrlList | ProgramList | Notes |
|-|-|-|-|-|-|-|
| [Dexed](https://github.com/asb2m10/dexed) | AU,VST3 | 🍎 | ✅ | ✅ | ✅ | stuck for other reasons, see issue #2 |
| [Dexed](https://github.com/asb2m10/dexed) | CLAP | 🐧 | ✅ | ✅ | N/A | clap_juce_extension does not support presets |
| [AudiblePlanets](https://github.com/gregrecco67/AudiblePlanets) | AU,LV2,VST3 | 🍎🐧 | ✅ | ✅ | ✅ | |
| [BYOD](https://github.com/Chowdhury-DSP/BYOD) | AU | 🍎 | ✅ | ✅ | ✅ | parameter catalog updates not supported by remidy |
| [Vital (old)](https://github.com/mtytel/vital) | AU | 🍎🐧 | ✅ | ✅ | N/A | After the first version, Vital is not open source anymore |
| [sfizz](https://github.com/sfztools/sfizz-ui) | AU | 🍎 | ✅ | ✅ | N/A | LV2 crashes |
| [RipplerX](https://github.com/tiagolr/ripplerx) | AU,LV2,VST3 | 🍎 | ✅ | ✅ |  ✅ | |
| [Surge XT](https://github.com/surge-synthesizer/surge) | AU,CLAP,VST3 | 🍎 | ✅ | ✅ | N/A | |
| [OctaSine](https://github.com/greatest-ape/OctaSine) | CLAP | 🍎🐧 | ✅ | ✅ | N/A | |
| [Vaporizer2](https://github.com/VASTDynamics/Vaporizer2) | AU,CLAP,LV2,VST3 | 🍎🐧 | ✅ | ✅ | N/A | needs some build tweaks to bring in non-VST3 formats |


## KnownToNotWork

UAPMD is still under heavy development and those unlisted plugins are also often not working. We welcome information on plugins that fails to instantiate or fails to show GUI. Other "feature X and Y not working" report are not much yet - there are many missing features.

| plugin | format | platform | What | Notes |
|-|-|-|-|-|
| #TCompressor etc. from Tracktion | AU | 🍎 | instantiation | crashes at `AudioUnitRender()` |
| Absynth 5 | AU | 🍎 | instantiation | no crash |
| Kontakt(6/7/8) | AU | 🍎 | UI | without UI it almost does not make sense. / VST3 versions work. / Other NI plugins in general work. |
| HISE | AU | 🍎 | UI | looks like its JUCE setOpaque() crashes |