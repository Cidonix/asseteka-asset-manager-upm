# Changelog

## [1.0.18]

- Search the entire library as you type. Clear Search to restore all assets.
- Click the Asseteka logo to open the store. Removed the separate store toolbar to give the library more space.

## [1.0.17]

- My Assets now shows the entire cover in each library row, preserving its original aspect ratio without cropping or stretching.

## [1.0.16]

- The Import Unity Package window now shows the product title and the downloaded version, for example SuperTween Pro v1.0.0. Capitalization, spacing and version dots are preserved.
- Only the temporary file name changes. The original archive, signature, SHA-256 and download cache stay unchanged.

## [1.0.15]

- Retains support for signed Unity packages from 1.0.13. Unity receives the original archive for signature verification.
- See the installed Asset Manager version next to the Asseteka logo.
- Closing the Unity package picker allows another import without a recovery prompt.
- Remove a cached download without removing files from your project, then download the latest archive.
- Search and sorting stay above the asset list. Asset details start at the top of the right pane.

## [1.0.13]

- Import signed `.unitypackage` files exported by Unity 6.6 and later. Asset Manager checks the archive and passes the original signed file to Unity for signature verification.
- Existing unsigned asset packages remain supported.

## [1.0.12]

- My Assets checks for new purchases and updates the first time you open it after starting a Unity project.
- Your saved library stays available during the check. Reopening the window uses the saved list. Select Refresh to check again at any time.
- Added a separate Editor assembly for Unity 7 beta to support the new UI Toolkit module layout.

## [1.0.11]

- New UPM installs use a short, readable path such as `AssetekaPackages/com.cidonix.unibridge/com.cidonix.unibridge-1.1.0.tgz`.
- UPM and ZIP installation records are stored in `AssetekaPackages/` at the project root. The manager can read records from previous layouts.
- Reinstalling a verified UPM release can register it from the new path while retaining the previous archive. Archive integrity is checked before installation.

## [1.0.10]

- My Assets shows the installed version next to the asset name when verified, or the available release version before installation.
- A yellow **Update** badge shows the newer compatible version the account can download, including a verified earlier release when the latest published version is unavailable.
- **Installed** and **Not Installed** stay in the same upper position. An available update appears directly below.

## [1.0.9]

- My Assets shows **Installed** or **Not Installed** for the current Unity project, with a **UPM** or **Asset** format badge. Installed UPM packages show their current version.
- New UPM installs use readable folders and filenames, such as `AssetekaPackages/com.cidonix.unibridge/…/com.cidonix.unibridge-1.1.0.tgz`.
- Existing UPM installations keep their original archive paths.

## [1.0.7]

- My Assets now shows the UPM version installed in the current project on the asset row.
- The version label refreshes when Unity registers an install, update, or removal.

## [1.0.6]

- Fixed slow archive downloads by running transfers and integrity checks independently of editor updates.
- Fixed a cancellation error that could appear when stopping an in-progress download.
- Reduced progress updates during large downloads to keep the editor responsive.

## [1.0.5]

- Fixed My Assets asking you to sign in again after closing and reopening the window. Your saved session and library now restore automatically.
- Closing the window while the session is being renewed preserves your sign-in for the next open.

## [1.0.4]

- Added a changelog to Unity Package Manager.
- Fixed the Changelog link to open the GitHub release history.
- Moved interrupted import actions next to the asset download controls and added a project recovery view.
- Added recovery tooltips and clarified the actions to resume an import, restore a previous version, or undo a first import.
- Replaced page navigation with a loaded asset count and Load more.
- Added Overview, Releases, and Images tabs to the asset details.
- Show a version-specific import or install action after the download is verified.

## [1.0.3] - 2026-11-20

- Made the import journal refresh automatically after a ZIP import or recovery and when you expand the section.
- Removed the manual refresh button. Resume and restore actions remain available for interrupted imports.

## [1.0.2] - 2026-11-19

- Fixed the missing README metadata error when installing the package from GitHub.

## [1.0.1] - 2026-11-19

- First public UPM release for the Windows Unity Editor.
- Added browser sign-in and access to the Asseteka library from the Editor.
- Supported ZIP and `.unitypackage` imports and installation and updates of UPM packages.
