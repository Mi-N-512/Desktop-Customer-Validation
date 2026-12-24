<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Customer Validation: Swing customer form checks name capitalization, phone length, dates and age and displays feedback.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-e76f00?logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Swing-6e7681" alt="Swing">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#build-and-run">Build and run</a> ·
  <a href="#known-limitations">Known limitations</a>
</p>

Swing customer form checks name capitalization, phone length, dates and age and displays feedback.

This is a full application.

## See it in action

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Animated walkthrough of the screens shown below">
</p>

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/0.png" width="400" alt="Start: The empty form."></td>
    <td align="center" width="50%"><img src="docs/screenshots/filled.png" width="400" alt="Filled in: Name, phone number, age and date."></td>
  </tr>
  <tr>
    <td align="center"><b>Start.</b> The empty form.</td>
    <td align="center"><b>Filled in.</b> Name, phone number, age and date.</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/screenshots/result.png" width="400" alt="Checked: The box at the bottom says which details are valid."></td>
  </tr>
  <tr>
    <td align="center"><b>Checked.</b> The box at the bottom says which details are valid.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real program, run on a separate hidden desktop with sample input.
- All names, addresses and numbers in the pictures are made up.

</details>

## Build and run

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

## Known limitations

- No actual authentication despite login label; phone not checked for digits; invalid dates and empty values can fail; repeated output accumulates.

<details>
<summary><b>Technical notes</b></summary>

### Stack and structure

Java SE; Java SE / Swing. Build system: Ant. Verified with JDK 21.0.1. Original configured Java level: ['1.8'].

`src/` contains application source where present; Maven projects use `src/main/java` and `src/test/java`. `nbproject/` and `build.xml` preserve portable NetBeans Ant build definitions.

### Configuration and data

No external account or secret configuration is required by the implemented code unless listed under dependencies or limitations. Local file inputs must be present in the working directory expected by the source parser.

### Verification

Build passed. 

Repairs:

- Use documented local dependency location for NetBeans AbsoluteLayout; binary ignored

### Source preparation and history

Published as a new clean snapshot with a GitHub noreply author. No original Git history was present in these NetBeans project folders. Source structure, build manifests, relevant assets and synthetic fixtures are retained. Original folders remain untouched. Related older copies, starters and archives are accounted for in the separate publication inventory. 

Private IDE state, machine paths, personal author metadata, original personal datasets, local databases, dependencies, generated build output and archives are excluded or replaced. Local real configuration and credentials must remain ignored. No discovered credentials were used. Only a credential’s owner can revoke it; this export does not establish whether an original credential was active.

</details>
