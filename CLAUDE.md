# PromptGenerator

The facts about this repo for an AI session. The development process is `process.md` in the repo `storybuilder-org/process`.

## What it is

A prototype console app for the StoryCAD Prompt Generator. It loads three JSON data files and prints story prompts from a menu of five profiles. The Prompt Generator is planned as a Blazor WASM site in this repo.

## Parts

| Part | What it holds |
|------|---------------|
| `PromptGenerator/PromptGenerator.csproj` | The console app, .NET 10. One source file, `Program.cs` |
| `PromptGenerator/Data/` | `Controls.json`, `Lists.json`, `Tools.json` |

The repo has no solution file and no tests. It states no build command.

Issue notes, designs, research and status logs never go in this repo. It is public. The development process says where they go.
