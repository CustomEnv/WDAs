# WDAs

Prebuilt WebDriverAgent (WDA) packages for the iOS simulator, so Appium XCUITest sessions
can start without building WDA on every run.

A build is tied to the Xcode version it was built with and to the `appium-xcuitest-driver`
version whose WebDriverAgent sources were used, so every combination has its own release.

## Build

Run the [Build WebDriverAgent](.github/workflows/build_wda.yml) workflow (Actions → Run workflow)
with the Xcode / `appium-xcuitest-driver` / Appium versions you need. It builds WDA on the
`xcode-27` runner and publishes the archive.

## Releases

| Tag | Asset |
| --- | --- |
| `wda-xcode<XCODE>-xcuitest<XCUITEST>` | `wda-xcode<XCODE>-xcuitest<XCUITEST>.tar.gz` |

The archive holds `Build/Products`, the iOS simulator WDA app is
`Build/Products/Debug-iphonesimulator/WebDriverAgentRunner-Runner.app`.

## Usage

```yaml
      - name: Download prebuilt WDA
        run: |
          curl -fsSL -o wda.tar.gz \
            "https://github.com/CustomEnv/WDAs/releases/download/wda-xcode27.2-xcuitest13.11.1/wda-xcode27.2-xcuitest13.11.1.tar.gz"
          mkdir -p "$RUNNER_TEMP/wda"
          tar -xzf wda.tar.gz -C "$RUNNER_TEMP/wda"
          echo "WDA_PATH=$RUNNER_TEMP/wda/Build/Products/Debug-iphonesimulator/WebDriverAgentRunner-Runner.app" >> "$GITHUB_ENV"
```

and the Appium capabilities:

```json
{
  "appium:usePreinstalledWDA": true,
  "appium:prebuiltWDAPath": "/path/to/WebDriverAgentRunner-Runner.app"
}
```

`usePreinstalledWDA` requires iOS 17+ (WebDriverAgent v13+).
