# Building

## l10n
Added i10n localisation to the application. Currently, `main.dart` provides an example of the scaffold syntax for the application title.
app_en.arb and app_nb.arb both define localisation strings; any new string must be added to both, and a description is necessary.
To generate localisation functions, run 
```
flutter gen-l10n
```

For the localisation .arb files, we use the structure of "identifier_string", where the identifier prefix describes the scope of the localisation string. The "g_" prefix is used for global/generic. Description should reflect usage of words and be generic for generic strings, such as "share something" and not "share via email". The specification must be in a scope such as "topbar_share".