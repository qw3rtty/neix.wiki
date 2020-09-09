# Table of Contents
* [Migrate via OPML](#migrate-via-opml)
* [Migrate from newsboat](#migrate-from-newsboat)

## Migrate via OPML
If you want to migrate your existing feeds of an any program (which can export your feeds as OPML), you can follow the steps below: 
1. Export your feeds collection as OPML
2. Import it: `neix -i <path>` (The path could be relative or absolute)

## Migrate from newsboat
If you already using newsboat and want to migrate or just try neix you can follow the steps below:
1. Export your feeds `newsboat -e > export.opml`
2. Import it: `neix -i export.opml`

You don't have to change the directory. It is possible to do both in the same directory.