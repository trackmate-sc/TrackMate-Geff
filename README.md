# TrackMate-Geff

Input / output of TrackMate files to GEFF.

## ⚠️ Archived, superseded by TrackMate v9

This repository is **archived and unmaintained**. Its functionality now
lives in TrackMate itself, in the `fiji.plugin.trackmate.io.geff` package
(`TmGeffWriter`, `TmGeffReader`, and the GEFF file dialog of the GUI), which
uses the new `org.litt.geff` API of geff-java.

The classes in this repository target the old `org.mastodon.geff` API of
geff-java, which no longer exists. They do not compile against any recent
version of geff-java, and there is no plan to port them: everything this
repository offered is now built into TrackMate v9 itself.

If you are looking for GEFF input / output for TrackMate, use TrackMate v9
or later: saving a model as a `.geff` file is part of the standard save
dialog, and loading `.geff` files is built into the file loader.
