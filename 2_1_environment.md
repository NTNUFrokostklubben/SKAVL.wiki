# Environment

In general, the app will be runnable though:
```shell
flutter pub get
flutter gen-l10n
```

However, not all software functionality will work without including certain submodules from other repositories.
There are scripts in this repo to fetch the latest version of each submodule used in this application.
These submodules should never be changed as they have pinned versions. 
If you want to change the functionality of a module, you can clone the repo for the module, change the functionality, 
make a local build and place it under the services folder as if it were a script fetched module.

**Submodule dependencies**

- [skavl-tiler](https://github.com/NTNUFrokostklubben/skavl-tiler)
- [skavl-anomaly-detection-module](https://github.com/NTNUFrokostklubben/anomaly-detection-module)
- [skavl-report-generation-module](https://github.com/NTNUFrokostklubben/report-generation-module)

## l10n
Added i10n localisation to the application. Currently, `main.dart` provides an example of the scaffold syntax for the application title.
app_en.arb and app_nb.arb both define localisation strings; any new string must be added to both, and a description is necessary.
To generate localisation functions, run 
```
flutter gen-l10n
```

For the localisation .arb files, we use the structure of "identifier_string", where the identifier prefix describes the scope of the localisation string. The "g_" prefix is used for global/generic. Description should reflect usage of words and be generic for generic strings, such as "share something" and not "share via email". The specification must be in a scope such as "topbar_share".

### Windows

To get the submodules, you must run all the fetch scripts under the scripts folder.
```
scripts/fetch_tiler.ps1
scripts/fetch_anomaly_detector.ps1
scripts/fetch_report_generator.ps1
```
This will fetch a version of each module as defined in `service-versions.json` and must correspond to a release tag for each module.

Once these modules are fetched, they will be moved into the build folder and started alongside the application

### Linux

To get the submodule, you must run the `scripts/fetch_tiler.sh1` script.
This will download the latest built stable Linux release for the tiler and place it under `services/tiler` along with a version tag.
This script can be re-run to download newer versions if they are present.

Once this is done, the tiler process should start automatically when the Flutter application starts.

Currently, the report and anomaly modules are not supported on Linux, so they will have to be run separately both during development and during deployment. Full Linux support might become a feature in the future.