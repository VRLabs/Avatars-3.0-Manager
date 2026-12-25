<div align="center">

# Avatars 3.0 Manager

[![Generic badge](https://img.shields.io/github/downloads/VRLabs/Avatars-3.0-Manager/total?label=Downloads)](https://github.com/VRLabs/Avatars-3.0-Manager/releases/latest)
[![Generic badge](https://img.shields.io/badge/License-MIT-informational.svg)](https://github.com/VRLabs/Avatars-3.0-Manager/blob/main/LICENSE)
[![Generic badge](https://img.shields.io/badge/Unity-2022.3.22f1-lightblue.svg)](https://unity3d.com/unity/whats-new/2022.3.22)
[![Generic badge](https://img.shields.io/badge/SDK-AvatarSDK3-lightblue.svg)](https://vrchat.com/home/download)

[![Generic badge](https://img.shields.io/discord/706913824607043605?color=%237289da&label=DISCORD&logo=Discord&style=for-the-badge)](https://discord.vrlabs.dev/)
[![Generic badge](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Fshieldsio-patreon.vercel.app%2Fapi%3Fusername%3Dvrlabs%26type%3Dpatrons&style=for-the-badge)](https://patreon.vrlabs.dev/)

A tool for managing playable layers and parameters for Avatars 3.0.

![Manager](https://github.com/VRLabs/Avatars-3.0-Manager/blob/main/Media/Web/Preview.webp?raw=true)

### ⬇️ [Download Latest Version](https://github.com/VRLabs/Avatars-3.0-Manager/releases/latest)


### 📦 [Add to VRChat Creator Companion](https://vrlabs.dev/packages?package=dev.vrlabs.av3manager)

</div>

---

## How to use

This tool merges animator controllers to your avatar's playable layer controllers and syncs to your avatar's expression parameters.

VRCSDK3 version 3.10.6 or later is required.

Open VRLabs > Avatars 3.0 Manager from the menu bar. Place your avatar in the "Avatar" field within the opened window.

Expand the playable layer to merge on and click "Add animator to merge". Place the animator controller to merge in the "Controller" field.

A suffix is appended to a new parameter if it shares its name with an existing parameter. Modify or remove suffixes as needed.

"Merge on current" merges on the avatar's controller, while "Merge on new" merges on a copy of it. Sync parameters as needed.

## Contributors

[Cibbi](https://github.com/Cibbi)

[Ksivl](https://github.com/ksivl)

## AI Usage

Since version 2.2.0, AI agents have been used to help speeding up the project development. The main uses are summarized as following:
- **Coding task**: agents used to speed up the coding effort of features, or bug hunting and fixing. Each change gets reviewed by multiple dev members.
- **Localization**: whenever we need new localization strings for new features, we asks out translator volunteers to help us in the localization effort. But due to the sporadic nature of the updates, sometimes localization for certain languages will remain incomplete on new updates to the non availability of volunteers for certain languages. To avoid dropping support of those languages, after some time we use AI to cover those localization holes, and we will keep a list of those holes here in the hope of new volunteers coming in to help us verifying/updating the localization with proper human written localizations. We will never implement a new language from scratch using AI, so we encourage people who see their language missing and willing to help to reach us out.

## Localization

This software is localized for the following languages:
- English
- German
- Spanish
- French
- Italian
- Hungarian
- Polish

List of AI localized keys that currently need human verification:
- **Spanish**: Params_OverParamMemoryWarning, Params_BitWidth, Params_Representation, Params_Unsigned, Params_Signed, Params_LerpDuration, Params_LerpDefault, Params_LerpCustom, Params_LerpSeconds, Params_Range, Params_Precision, Params_ResetAdvanced, WD_OnlyProblematic, WD_NoProblematicStates

## License

Avatars 3.0 Manager is available as-is under MIT. For more information see [LICENSE](https://github.com/VRLabs/Avatars-3.0-Manager/blob/main/LICENSE).

​

<div align="center">

[<img src="https://github.com/VRLabs/Resources/raw/main/Icons/VRLabs.png" width="50" height="50">](https://vrlabs.dev "VRLabs")
<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Empty.png" width="10">
[<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Discord.png" width="50" height="50">](https://discord.vrlabs.dev/ "VRLabs")
<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Empty.png" width="10">
[<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Patreon.png" width="50" height="50">](https://patreon.vrlabs.dev/ "VRLabs")
<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Empty.png" width="10">
[<img src="https://github.com/VRLabs/Resources/raw/main/Icons/Twitter.png" width="50" height="50">](https://twitter.com/vrlabsdev "VRLabs")

</div>
