# Developer Guide

## Requirements

- Windows 10 or 11, x64.
- .NET 8 SDK.
- Visual Studio 2022 17.8+ is optional.

## Run and publish locally

From the repository root, run:

```powershell
Scripts\build.bat
```

Or start the app with:

```powershell
dotnet run --project src\GenshinWishTracker.csproj -c Release
```

To publish the standalone app executable:

```powershell
Scripts\publish.bat
```

The app is a WPF project in `src`. The Windows installer project is in `Setup`.

## Publish a GitHub Release

1. Set `<Version>` in `src\GenshinWishTracker.csproj` to the release version.
2. Push the matching plain version tag (without a `v` prefix). For example:

   ```powershell
   git tag 1.0.1
   git push origin 1.0.1
   ```

3. The **Publish release** workflow verifies that the tag matches the project version, builds the
   app and installer, generates `GenshinWishTracker.exe.sha256`, and uploads all three release
   assets.
4. Check the repository's Actions page for workflow success and the Releases page for the assets.

The app updater and installer require the EXE and checksum assets to be attached to the release.
The checksum detects incomplete or corrupted downloads; it does not protect against compromise of
the GitHub account that publishes the release.

## Project license

The project uses the MIT License. See the repository's `LICENSE` file.
