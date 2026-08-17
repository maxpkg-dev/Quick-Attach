# Quick Attach for MaxPkg

Quick Attach creates an Editable Poly, Editable Mesh, or spline from the selected 3ds Max objects. Objects can be attached into one result or divided by material. The tool also includes the original Specify and Reset editable-normal actions.

## Authorship and adaptation permission

The original **Quick Attach v1.82** script was created by **Xiruim (Anton Morozov)**.

The author gave full permission to modify and adapt this script for MaxPkg. This repository contains that authorized MaxPkg adaptation. The adaptation changes the installation and launch flow only; authorship of the original tool and its runtime behavior remains credited to Xiruim.

## MaxPkg installation

MaxPkg is the only supported installation system for this adapted package.

1. Open this project in Autodesk 3ds Max.
2. Run `maxpkg-packager.ms`.
3. Confirm the project fields and click **Build MZP**.
4. Run or drag the generated `.mzp` into 3ds Max.
5. Complete the standard MaxPkg installation window.
6. Select one or more scene objects and run **Quick Attach** from the MaxPkg toolbar/category.

The generated main macro is owned by MaxPkg. It launches the packaged runtime directly from `$temp\<packageGuid>`; the package does not install or invoke the original `.mcr` macro.

## Packager configuration

- Package name: `Quick Attach`
- Package version: `1.8.2` (the semantic-version equivalent of original version 1.82)
- Entry file: `quickattach.ms`
- Compile entry: enabled (`.ms` is packaged as `.mse`)
- Files List: `quickattach.ms` only
- Create 3ds Max Button: enabled
- Show In MaxPkg Toolbar: enabled
- Standard hooks: `_install.ms` and `_uninstall.ms`
- Custom install/uninstall scripts: none
- Build Path Remap: none
- Extra macros: none
- Minimum 3ds Max version: 2012
- Package GUID: `f120c6d9-ee56-4c37-98da-549154c0cc7c`

`maxpkg-packager.ini` contains absolute source paths because that is how MaxPkg Packager stores its local project state. If the repository is moved, reselect the output folder, SVG icon, and `quickattach.ms` in the Packager UI before building. These paths are build-time metadata only and are not embedded as runtime dependencies.

## Migration notes

The original project contained a single `quickattach_v1.82.mcr` file. It did not contain a separate installer, uninstaller, resource bundle, startup script, settings store, or user-data files.

Original behavior and its MaxPkg handling:

- The original `.mcr` registered a `Quick_Attach` macro in the `# Scripts` category and opened the rollout when that macro was executed.
- MaxPkg now creates and removes the user macro, installs the package SVG icon, and publishes the button in the MaxPkg category/toolbar.
- `quickattach.ms` is a direct runtime entry: loading it immediately opens the rollout (or keeps the original selection warning). It does not register another macro and does not run any installer.
- The complete attach, divide-by-material, spline, renderable-shape, progress, abort, pivot, Specify normals, and Reset normals behavior is preserved.
- There are no settings or user data to migrate, overwrite, or delete. Updates therefore leave unrelated user data untouched.
- No custom setup or cleanup was needed. The standard MaxPkg hooks are included unchanged.

Intentionally removed from the package runtime:

- The original `macroScript` wrapper, category, tooltip, and built-in `BodyObjects` icon declaration. MaxPkg generates the macro and installs the SVG icon instead.
- Any standalone or fallback installation path. There was no legacy installer in the supplied project, and none was added.

## Files

Added:

- `quickattach.ms` - direct MaxPkg runtime entry.
- `maxpkg-icon.svg` - square package and toolbar icon.
- `maxpkg-packager.ms` - standard MaxPkg Packager.
- `maxpkg-packager.ini` - prepared local project configuration.
- `maxpkg-changelog.ini` - release metadata for 1.8.2.
- `_install.ms` - unmodified standard MaxPkg installer hook.
- `_uninstall.ms` - unmodified standard MaxPkg uninstaller hook.
- `README.md` - licensing, installation, migration, and validation notes.

Excluded from the MaxPkg Files List and final package runtime:

- `quickattach_v1.82.mcr` - supplied original source, analyzed during migration and excluded from the adapted project and package.
- MaxPkg project/support files (`maxpkg-packager.ms`, `maxpkg-packager.ini`, and `README.md`).
- `_install.ms`, `_uninstall.ms`, `maxpkg-icon.svg`, and `maxpkg-changelog.ini` are not manually added to the Files List; MaxPkg Packager includes them in their standard generated locations.

## Validation status

Validation confirms:

- The runtime contains no `fileIn`, `include`, shell command, installer call, uninstaller call, `MaxPkg == undefined` fallback, hardcoded GUID, user name, 3ds Max version folder, drive letter, or package temp path.
- Only the direct runtime entry is selected in the Files List.
- The standard hooks are byte-for-byte copies from the MaxPkg Packager reference project.
- The SVG uses a square `64 x 64` viewBox.
- No existing settings or user data are deleted during install or update.
- MaxPkg Packager 1.1.5 successfully built `dist/quick-attach@1.8.2@f120c6d9-ee56-4c37-98da-549154c0cc7c.mzp` in 3ds Max 2027.
- The source entry loaded and created its rollout in 3ds Max 2027 Batch.
- The compiled `quickattach.mse` from the extracted 3ds Max `$temp\<packageGuid>` folder loaded and created its rollout in 3ds Max 2027 Batch.

The interactive installer UI, generated toolbar button, attach operations, normals actions, update over a previous installed version, and uninstall still require a manual test in normal 3ds Max; batch mode cannot exercise those UI flows safely.

## Reference

This adaptation follows the [MaxPkg Packager project and documentation](https://github.com/maxpkg-dev/max-dev-tool).
