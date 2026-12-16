# WalkingTec.Mvvm (WTM)

.NET rapid-development MVVM framework (v10.0.0-alpha) targeting `net10.0`. Supports LayUI, React, VUE, VUE3, and Blazor UIs. NuGet packages: `WalkingTec.Mvvm.Core`, `WalkingTec.Mvvm.Mvc`, `WalkingTec.Mvvm.TagHelpers.LayUI`.

## Project

- **Solution**: `WalkingTec.Mvvm.sln`
- **Stack**: .NET 10.0 / ASP.NET Core / EF Core / MSTest + Moq
- **Entry points**: library, not an executable. Demos in `demo/` (ConsoleDemo, Vue3Demo, BlazorDemo, ReactDemo, VueDemo).
- **Version**: `version.props` → 10.0.0 (debug suffix: alpha); shared build props also in `common.props`
- **Test projects**: `test/WalkingTec.Mvvm.Core.Test`, `test/WalkingTec.Mvvm.Mvc.Test`, `test/WalkingTec.Mvvm.Admin.Test`, `test/WalkingTec.Mvvm.Test.Mock` (shared mocks/fixtures)
- **Not a git repo by default tooling**: verify with `git status` before assuming branch/commit workflows

## Commands

```powershell
# Build entire solution
dotnet build WalkingTec.Mvvm.sln

# Run all tests
dotnet test WalkingTec.Mvvm.sln

# Run Core tests only
dotnet test test/WalkingTec.Mvvm.Core.Test/WalkingTec.Mvvm.Core.Test.csproj

# Build a single project
dotnet build src/WalkingTec.Mvvm.Core/WalkingTec.Mvvm.Core.csproj
```

## Architecture

```
src/
├── WalkingTec.Mvvm.Core/         ← Core framework (VM base classes, Models, DataContext, Extensions)
│   ├── Models/                   ← BasePoco, TopBasePoco, PersistPoco, TreePoco + built-in entities
│   ├── BaseCRUDVM.cs             ← Single-table CRUD (DoAdd/DoEdit/DoDelete/DoRealDelete)
│   ├── BasePagedListVM.cs        ← Paged-list with search & export
│   ├── BaseImportVM.cs           ← Excel import via template
│   ├── BaseBatchVM.cs            ← Batch operations (delete, edit group)
│   ├── BaseVM.cs                 ← Root VM base (Wtm context, DC, Session, InitVM/ReInitVM)
│   ├── DataContext.cs            ← EF Core DbContext base (FrameworkContext)
│   └── WTMContext.cs             ← Per-request context bag
├── WalkingTec.Mvvm.Mvc/          ← MVC/API layer
│   ├── BaseController.cs         ← MVC controller base
│   ├── BaseApiController.cs      ← REST API controller base
│   ├── CodeGenVM.cs              ← Code generator (scaffolds Models/VMs/Controllers/Views)
│   ├── _FrameworkController.cs   ← Built-in admin pages (user, role, menu, log…)
│   └── GeneratorFiles/           ← T4-like templates for code-gen output
└── WalkingTec.Mvvm.TagHelpers.LayUI/  ← LayUI Tag Helpers (Form, Grid, Panel, Dialog, Tree…)

Other `src/` items: `WalkingTec.Mvvm.Demo` (shared demo models/VMs used by demos and tests), `WTMAI` (AI-assist helpers).
```

**Model hierarchy**: `TopBasePoco` (Guid ID) → `BasePoco` (+CreateTime/CreateBy/UpdateTime/UpdateBy) → `PersistPoco` (+IsValid, soft-delete) / `TreePoco` (+ParentId, hierarchy).

**VM hierarchy**: `BaseVM` → `BaseCRUDVM<T>` / `BasePagedListVM<T, S>` / `BaseImportVM<T, M>` / `BaseBatchVM<M, E>`.

## Conventions

- **Formatting**: spaces (4 for .cs, 2 for .json/.cshtml/.xml/props), UTF-8, LF-final, trailing whitespace trimmed. `dotnet_sort_system_directives_first = true`. See `.editorconfig`.
- **Naming**: PascalCase for public, `_camelCase` for private fields. VM classes: `{Entity}VM`, `{Entity}ListVM`, `{Entity}Searcher`, `{Entity}BatchVM`, `{Entity}ImportVM`.
- **Models**: inherit `TopBasePoco` / `BasePoco`. Use `[Display(Name="…")]`, `[Required]`, `[StringLength]` DataAnnotations. Navigation properties with `[NotMapped]` where needed.
- **Tests**: MSTest (`[TestClass]`, `[TestMethod]`, `[DataTestMethod]`/`[DataRow]`). Use `MockWtmContext.CreateWtmContext` + in-memory EF Core (`DBTypeEnum.Memory`). Assert via fresh `DataContext` instances. Tests in `WalkingTec.Mvvm.Core.Test` namespace.
- **Doc comments**: XML doc comments in Chinese (中文) on public APIs. Interface methods paired with XML `<summary>`.
- **Async**: sync/async pairs provided (e.g., `DoAdd()` + `DoAddAsync()`).
- **WTM context**: VM gets `Wtm` (WTMContext) injected via Controller; it exposes DC, Session, Cache, LoginUserInfo, ConfigInfo, UIService. Call `CopyContext(BaseVM)` to propagate across sub-VMs.

## Notes

- **Dev guide for LLM/agents**: `docs/wtm-dev-guide.md` — complete coding patterns (Model/VM/Controller/Vue3), permission attribute matrix, AI integration, and a verified pitfall list. Read it before writing framework code.
- Full coding guide memory: `wtm-coding-guide` (code-generation patterns for Models/VMs/Controllers/front-end).
- WTM docs: http://wtmdoc.walkingtec.cn

## Agent discipline（改代码纪律，违反过一次，勿再犯）

- **禁止顺手改参数**：改动任何接口调用的参数/URL 前，必须先查该参数在后端的语义与副作用。案例：前端 `checkuserinfo` 被顺手加 `IsApi=false`，而后端 `IsApi=false` 会跳过 `SetAttributesForApi`（不生成 Menus/Actions），导致正式模式干净登录后路由全空。该值必须是 true（或不传，默认 true）。
- **被掩盖的回归也要验证**：改动后即使当前环境看起来正常，要想清楚是什么在掩盖（如 QuickDebug 短路、浏览器 sessionStorage 缓存）；至少验证一个"干净会话"（清存储+重新登录）下的主链路（登录→菜单→任一页面→AI助手）。
- **权限相关接口改动必须双模式验证**：`IsQuickDebug=true/false` 下行为不同，改权限/登录链路的代码要在两种模式各跑一遍核心流程。
- **前端有 sessionStorage 兜底**：`userInfos` 优先读 `wtm-vue:userInfo` 缓存（`stores/userInfo.ts`），不调接口。排查用户信息问题必须先清该缓存再测，否则测的是旧数据。
- **真实密钥禁止入库**：LLM key、连接串密码等一律走 `dotnet user-secrets`（Vue3Demo 的键为 `Llm:ApiKey`，csproj 已有 UserSecretsId）或环境变量，不写入 appsettings、测试固件或任何被跟踪文件。提交钩子（`.githooks/pre-commit`，需 `git config core.hooksPath .githooks` 启用一次）会拦截 sk-、私钥、常见 token 格式，CI 的 secret-scan 工作流兜底。
- **Vue3Demo 目录对 git status 失明**：该目录 700+ 文件设了 skip-worktree 且整体写入 `.git/info/exclude`，`git status`/`git diff`（含 `--cached`）看不到它的任何变化，曾因此误判"appsettings 的 key 已提交 GitHub"。涉及该目录的提交，先 `git ls-files -v demo/WalkingTec.Mvvm.Vue3Demo | findstr /b S` 确认标记，再 `git update-index --no-skip-worktree <file>` 后显式暂存，提交完把标记加回去。pre-commit 钩子已加底层比对兜底（ls-files vs ls-tree，skip-worktree 骗不过）：该目录索引与 HEAD 不一致时拦截提交，确要提交用 `--no-verify`。另：本机 VS 自带 git 的 `update-index --index-info` 已损坏（喂回 ls-files 自己的输出也报 malformed），需要重置索引用 `git read-tree HEAD`（只动索引不碰工作区）。**`read-tree` 会清空该目录全部 skip-worktree 标记**（2026-12-16 因此丢过一次：VS 把该目录 113 个本地改动全部暂存，靠钩子拦下），重置后必须补回：`git ls-files -z -- demo/WalkingTec.Mvvm.Vue3Demo | git update-index --skip-worktree -z --stdin`，再用上面的 `findstr /b S` 确认数量。
