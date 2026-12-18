# Command-Line Options

You can choose the interface language, open the log window, or set the initial window size when you launch Quant. The examples below use Windows PowerShell from the folder containing `Quant.exe`.

## Choose a language

To start Quant in German, use `--lang` followed by the language code.

```powershell
.\Quant.exe --lang de
```

You can also use an equals sign, as in `--lang=de`.

| Code | Language |
| --- | --- |
| `de` | German |
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `it` | Italian |
| `ja` | Japanese |
| `ko` | Korean |
| `pt-BR` | Brazilian Portuguese |
| `zh-Hans` | Simplified Chinese |

If you omit the code or specify an unsupported language, Quant tries your system’s display language. If that language is unavailable, Quant uses English.

## Open the log window

Use `--log` to see startup messages while troubleshooting an analyzer connection.

```powershell
.\Quant.exe --log
```

The aliases `--open-log` and `--show-log` have the same effect. For log file size and retention, see [Logging](settings.md#logging).

## Set the startup window size

Use `--window-size` followed by the width and height in screen pixels, separated by an `x`. Quant centers the window on the startup screen.

```powershell
.\Quant.exe --window-size 1280x720
```

You can also write `--window-size=1280x720`. The requested size applies at startup. You can resize the window afterward.

## Combine options

This command opens Quant in Japanese with the log window visible and requests a 1600 × 900 main window.

```powershell
.\Quant.exe --lang ja --log --window-size 1600x900
```
