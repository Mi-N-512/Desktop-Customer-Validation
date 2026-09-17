# Desktop-Customer-Validation

Swing customer form checks name capitalization, phone length, dates and age and displays feedback.

This is a full application. It is preserved as an educational implementation; the limitations below describe its actual scope.

## Implemented behavior

- Swing customer form checks name capitalization, phone length, dates and age and displays feedback.

## Stack and structure

Java SE; Java SE / Swing. Build system: Ant. Verified with JDK 21.0.1. Original configured Java level: ['1.8'].

`src/` contains application source where present; Maven projects use `src/main/java` and `src/test/java`. `nbproject/` and `build.xml` preserve portable NetBeans Ant build definitions.

## Prerequisites and commands

Use JDK 21 and Apache Ant 1.10+. Run from this repository root.

Declared dependencies: NetBeans AbsoluteLayout library (version not specified).

Copy `AbsoluteLayout.jar` from a licensed NetBeans 18 installation (`java/modules/ext/`) into the ignored `lib/` directory. The build uses `lib/AbsoluteLayout.jar`. This installed dependency was used for verification, not committed.

```text
ant jar
```

Run a selected entrypoint after a successful build (PowerShell/Windows):

```text
java -cp "build/classes;lib/*" jFGUI
```

On Linux/macOS replace the classpath semicolon with a colon. Swing applications need a graphical desktop.

Entrypoints:

- `jFGUI`

No meaningful original automated test suite was found. A successful build is not proof that every feature works.

## Configuration and data

No external account or secret configuration is required by the implemented code unless listed under dependencies or limitations. Local file inputs must be present in the working directory expected by the source parser.

## Verification

Build passed. Interactive application flow was not exercised. 

Repairs:

- Use documented local dependency location for NetBeans AbsoluteLayout; binary ignored

## Known limitations

- No actual authentication despite login label; phone not checked for digits; invalid dates and empty values can fail; repeated output accumulates.

## Source preparation and history

Published as a new clean snapshot with a GitHub noreply author. No original Git history was present in these NetBeans project folders. Source structure, build manifests, relevant assets and synthetic fixtures are retained. Original folders remain untouched. Related older copies, starters and archives are accounted for in the separate publication inventory. 

Private IDE state, machine paths, personal author metadata, original personal datasets, local databases, dependencies, generated build output and archives are excluded or replaced. Local real configuration and credentials must remain ignored. No discovered credentials were used. Only a credential’s owner can revoke it; this export does not establish whether an original credential was active.
