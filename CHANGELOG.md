# Changelog

## Unreleased

- Fixed: PHP warnings and deprecation notices for empty settings and a missing `cssdisabled` parameter.
- Fixed: `?cssdisabled=1` threw an error (caught by the framework and logged) for users who see dark mode.
- Fixed: error on pages without a logged-in user.
- Changed: color settings use the color picker. Only hex, `rgb()`/`rgba()` and named colors are accepted, so a setting can't add other CSS.
- Fixed: with background brightness "Same", or "Specify" with a color left blank, the other backgrounds now use the primary color instead of staying light.
- Changed: the user name list labels now match what the module does (a blank system list means only administrators see dark mode).
- Changed: debug output goes to the module log instead of the browser console.
