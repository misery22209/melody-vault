# M!ZERE MELODY VAULT 1.0.0 — release candidate guide
Windows x64: extract the installer artifact, run Setup, then in FL Studio open Options > Manage plugins and scan for new plugins. The installer is unsigned; verify its origin before running it. The standalone application is optional. The factory library is installed under ProgramData/Mizere Melody Vault/Factory Library.

Choose an instrument category, genre suggestion or search text, then select a factory sound and Load factory sound. Preview loads the sound into the selected layer and auditions C4. Random chooses a matching entry. Genre suggestions are category-based, not individually curated. Refresh rescans the library.

Select a layer and root MIDI note before importing a sample. Use the existing trim, reverse and loop controls to edit it. Multisample maps are session-only. Use Advanced FX for additional effects. Use Export pack to save a four-layer instrument and Import pack to restore it; Pack folder opens the local pack directory for file management. Packs are individual instruments, not multi-preset collections.

Beta checklist: install on Windows, scan in FL Studio, audition sounds across categories, test effects and MIDI generation/export, save and reopen a project, export/import a pack, test standalone and uninstall. Report version, DAW version, steps and errors. Automated validation does not replace these tests.

Release status: RC1, not approved for public release. Factory verification runs during CMake configuration; inspect its output for the 1000-file success message.
