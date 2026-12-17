# Publishing BatteryHub to WinGet

This guide covers the automated release workflow for the official package
`krisgfx9.WirelessDeviceBatteryMonitor`. The workflow uses
[`vedantmgoyal9/winget-releaser`](https://github.com/vedantmgoyal9/winget-releaser), which invokes Komac to update the existing package in `microsoft/winget-pkgs` and open a pull request.

## One-time setup

1. Publish the package's first manifest version to `microsoft/winget-pkgs`. The action updates an existing package; it does not onboard a new package identifier. See [`winget/README.md`](../winget/README.md) for the initial submission steps.
2. Fork [`microsoft/winget-pkgs`](https://github.com/microsoft/winget-pkgs) into the GitHub account that owns the token. The workflow currently sets `fork-user: krisgfx9`, so the fork must be at `github.com/krisgfx9/winget-pkgs`. Change that input if the fork is owned by another account.
3. Create a GitHub **classic personal access token** with the `public_repo` scope and add it under the source repository's **Settings → Secrets and variables → Actions** as the exact secret name `WINGET_TOKEN`. The token must belong to the account owning the fork. Do not put the token in the workflow file.

The action also uses the workflow's built-in `GITHUB_TOKEN` for operations in this repository; the PAT secret is used for the WinGet fork and pull request. If using a fine-grained token instead, grant access to the `winget-pkgs` fork with **Contents: Read and write** and **Pull requests: Read and write**, and authorize it for the public upstream repository as needed to create the pull request. Fine-grained token support can depend on GitHub's current cross-repository API behavior; the workflow's documented, established setup is the classic `public_repo` token.

## Values that must stay aligned

| Value | Current value | Update these locations together |
| --- | --- | --- |
| Package identifier | `krisgfx9.WirelessDeviceBatteryMonitor` | `identifier` in `.github/workflows/winget.yml`; all three manifest files under `winget/manifests/k/krisgfx9/WirelessDeviceBatteryMonitor/`; the manifest directory path and this guide |
| Publisher | `Krisgfx Development` | `AppPublisher` in `installer/BatteryHub.iss`; `CompanyName` in `res/app.rc`; `Publisher` in the default-locale manifest; `AppsAndFeaturesEntries[].Publisher` in the installer manifest |
| Inno Setup AppId | `{7E0B5C2A-3F4D-4C8E-9B61-2D5A8F1C4E93}` | `AppId` in `installer/BatteryHub.iss`; `AppsAndFeaturesEntries[].ProductCode` in the installer manifest must be that GUID plus `_is1` |

The AppId is also the installed application's ARP uninstall key. Changing it changes the product code WinGet uses to recognize existing installs. Keep it unchanged when only fixing publisher identification. The package identifier is separate from the display name (`BatteryHub`) and from the publisher.

The committed installer manifest is the source of the expected WinGet ARP match:

```yaml
AppsAndFeaturesEntries:
  - DisplayName: BatteryHub
    Publisher: Krisgfx Development
    DisplayVersion: 1.1.0
    ProductCode: '{7E0B5C2A-3F4D-4C8E-9B61-2D5A8F1C4E93}_is1'
```

`winget-releaser`/Komac updates the already published manifest version in the upstream repository; the action does not expose an input for arbitrary `AppsAndFeaturesEntries`. Ensure the initial manifest submitted to `microsoft/winget-pkgs` contains these values. When changing the metadata later, update the local manifests and make sure the upstream package's existing manifest has the same ARP entry before relying on automated updates.

## Run and verify a release

The workflow `.github/workflows/winget.yml` runs when a GitHub release is published, and also supports **Actions → Publish to Winget → Run workflow** (`workflow_dispatch`). For a manual run, enter the version without the `v` prefix (for example, `1.2.3`). The release asset filter expects the Inno Setup executable, such as `BatteryHub-Setup-1.2.3.exe`.

1. Publish a release with a version tag such as `v1.2.3`, or manually dispatch the workflow after the matching release and setup asset exist.
2. Open the workflow run and confirm it creates a pull request against `microsoft/winget-pkgs`. Review the generated manifests for the exact package identifier, `Publisher`, and `ProductCode` values above before merging.
3. After the pull request is merged and the community source has refreshed, install or upgrade the package and check Windows' installed-app inventory:

   ```powershell
   winget source update
   winget list --id krisgfx9.WirelessDeviceBatteryMonitor --exact
   winget list --name BatteryHub
   ```

   Confirm the installed entry reports the expected package ID and publisher, and that the installed Inno Setup product code matches the manifest. The name-only query helps reveal similarly named entries; it is not by itself proof that WinGet selected the right package. For a clean install check, use `winget install --id krisgfx9.WirelessDeviceBatteryMonitor --exact` on a machine where BatteryHub is not already installed.

The repository guard in the workflow intentionally limits publication to `krisgfx9/Wireless-Device-Battery-Monitor`; a fork must adjust that guard, package metadata, fork owner, and secret setup before it can publish independently.
