# Repository Guidelines

本仓库当前内容精简，以下规范以“保持一致、记录明确”为原则，适用于后续逐步扩展。请在新增结构、脚本或流程后及时更新本文件。

## Project Structure & Module Organization

- 当前根目录仅包含 `README.md` 与 `AGENTS.md`，尚未建立源码、测试或资源目录。
- 新增目录时建议采用约定俗成的层级，例如 `src/`（源码）、`tests/`（测试）、`assets/`（静态资源），并在本节补充实际路径与职责说明。

## Build, Test, and Development Commands

- 目前未发现构建/运行/测试脚本（如 `package.json`、`Makefile` 等）；若新增，请在此列出并简要说明用途。
- 示例（仅供格式参考）：`npm run dev`（本地开发）、`npm test`（执行测试）、`make build`（构建产物）。

## Coding Style & Naming Conventions

- 优先遵循所用语言的官方风格；在同类文件中保持缩进、换行、命名一致。
- 若无既有约定，建议使用 LF 换行、UTF-8 编码；文件名使用小写短横线（如 `game-loop.ts`）。
- 引入格式化/静态检查工具后，请在此处记录（例如 ESLint/Prettier、Black/ruff）。

## Testing Guidelines

- 当前暂无测试框架与覆盖率要求。
- 新增功能时建议同步补充单元测试与必要的集成测试，并在 `tests/` 下按生态惯例命名（如 `*.test.*` 或 `*_test.*`）。
- 具体测试运行命令以“Build, Test, and Development Commands”章节为准，新增后务必补齐。

## Commit & Pull Request Guidelines

- Git 历史仅有 `init`，暂无可推断的提交规范；建议使用简洁命令式动词开头，如 `add README`、`fix input lag`。
- PR 需包含：变更摘要、验证方式（已运行的命令或手动验证步骤），如影响界面请附截图。

## Agent-Specific Notes

- 若新增自动化检查（lint/format/test），请保证提交前可本地通过；无法验证需在 PR 中说明原因。
- 本文件是协作基线，新增约定后及时更新以避免口头约定流失。
