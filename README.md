# XmlDocToMd

`XmlDocToMd` is a standalone CLI that converts C# XML documentation files into deterministic Markdown output.

## Command

```powershell
dotnet run --project ./XmlDocToMd -- generate --xml ./input.xml --output ./out --replace
```

## Options

- `--config <path>` Optional JSON config file.
- `--project <path>` Repeatable path to a `.csproj`. XML path is resolved from project settings.
- `--xml <path>` Repeatable path to XML documentation file.
- `--output <path>` Output directory for generated markdown.
- `--replace` Fully replace output directory before writing.
- `--dry-run` Show planned actions without writing files.
- `--verbose` Print verbose processing information.
