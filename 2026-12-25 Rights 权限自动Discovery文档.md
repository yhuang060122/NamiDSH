---
title: Rights 权限自动Discovery文档
port: France 号·职业航线
para: Project
topic: Technology & Software Engineering/系统设计
type: reference
status: active
aliases:
  - rights-authorization-phase2-handoff
  - Rights Authorization — Phase 2 Handoff
tags:
  - authorization
  - dotnet
  - angular
  - permission-discovery
  - minimal-api
source: Downloads/rights-authorization-phase2-handoff.md
created: 2026-12-25
updated: 2026-12-28
---

# Rights Authorization — Phase 2 Handoff

> [!abstract] 摘要
> 本文档为权限授权（Rights Authorization）：
> - Phase 1（SQL Server `Rights` 表）已完成；
> - Phase 2.3（**Route-based Right Naming** 正式命名规范）已确定，后续 2.1 与 2.2 的 Discovery 统一按此规范输出；
> - Phase 2.1（.NET 11 Minimal API Endpoint Discovery + `/internal/permissions`）
> - 与 Phase 2.2（Angular 21.2 Page Discovery + `assets/permissions.json`）
> 
> 已给出设计与初版方案，待按正式命名规范与验收项验证并修正脚本后推进至 Worker 同步与运行时鉴权。核心原则是保持最小实现，不引入第二份手工权限定义，不重构现有 Authentication。
> 状态：Phase 1 已完成；Phase 2.3 命名规范已定；Phase 2.1、2.2 设计与初版实现已讨论，需按本文件中的验收项验证。
> 目标：保持最小实现，不引入第二份权限定义，不重构现有 Authentication。

> [!question] 待确认项
> 1. **现有 `Rights` 表历史数据对齐**：确认既有 `Rights` 记录与新的 Route-based Right Naming（`resource_type + resource_identifier + http_method`）如何迁移或映射。
> 2. **Worker 访问 `/internal/permissions` 的认证方式**（阻塞 Phase 2.4）：需按 Worker 实际身份认证方式确定具体授权策略。

## 1. 项目背景

- Backend：.NET 11，Minimal API。
- API 路由集中在 `Routes.cs`，通过 `RouteGroupBuilder`、`MapGroup()` 和 Extension Methods 注册；不使用 Controllers。
- API 使用 API Versioning，当前路由组示例：`/api/v{version:apiVersion}`。
- Frontend：Angular 21.2，TypeScript 5.9.3。
- Angular Routes 使用 `Routes` 数组，包含 `children`、`loadChildren`、`loadComponent` 等。
- SQL Server 已有 `Rights` 表。
- Solution 中有 `Aero.Application`、`Aero.WebApi`、`Aero.Worker`、`Aero.Worker.WebApi`。
- Worker 有两种启动方式：
  1. 直接运行 `Aero.Worker`。
  2. 通过 `Aero.Worker.WebApi` 的 `/launch` URL，由 `IWorkerLauncher` 启动 Worker。
- Worker 可能独立于 WebApi 进程运行，因此不能直接注入并读取另一个进程的 `EndpointDataSource`。


Minimal Architecture

```text
Existing .NET 11 APIs ───┐
                             │
Existing Angular Routes ──┤
                             ▼
                 Permission Discovery Worker
                             │
                   Discover + Synchronize
                             ▼
                    SQL Server: Rights
                             │
              ┌──────┴───────┐
              ▼                             ▼
      .NET API Authorization        Angular Page Guard
      Dynamic Policy + Handler      RightService + Guard
```


## 2. 核心设计决定

### 2.1 统一 Permission Definition（Route-based Right Naming）

不再生成独立的业务 `code`，直接使用标准化后的 Route 作为 `resourceIdentifier`。API 和 PAGE 使用同一个 JSON 结构：

```json
[
  {
    "resourceType": "api",
    "resourceIdentifier": "/api/funds",
    "httpMethod": "GET"
  },
  {
    "resourceType": "page",
    "resourceIdentifier": "/dashboard/fund-overview",
    "httpMethod": null
  }
]
```

字段：

| Field | Meaning |
| --- | --- |
| `resourceType` | 固定为 `api` 或 `page` |
| `resourceIdentifier` | 标准化后的 Route：API 为去掉版本段与参数约束的 Route Template（如 `/api/funds`、`/api/funds/{id}`）；PAGE 为以 `/` 开头的完整 Angular Route Path（如 `/dashboard/fund-overview`、`/funds/:id`） |
| `httpMethod` | API 为大写 HTTP Method（`GET` / `POST` / `PUT` / `DELETE` 等）；PAGE 固定为 `null` |

C# record：

```csharp
public sealed record PermissionDefinition(
    string ResourceType,
    string ResourceIdentifier,
    string? HttpMethod
);
```

### 2.2 Permission 的来源

不手工维护 Permission Catalog。

- API Rights：从 WebApi 最终注册的 ASP.NET Core Endpoints 自动发现。
- PAGE Rights：从 Angular 现有 Route Tree 自动发现。
- Angular Route 是 PAGE Permission 的唯一来源。
- 不新增 `[RequireRight]`。
- 不要求新增 Angular `data.right`。
- 现有 `data.requiredRight` 是当前遗留实现；迁移时再逐步处理，不作为新定义来源。

### 2.3 Worker 如何取得两类定义

采用 HTTP + JSON Manifest，不让 Worker 跨进程访问 WebApi 内存对象：

1. Worker 调用 WebApi 的内部 Discovery URL，读取 API Permission JSON。
2. Worker 通过 URI 读取 Angular 静态资源 `assets/permissions.json`，读取 PAGE Permission JSON。
3. Worker 合并两份定义，后续统一同步至 SQL Server `Rights` 表。

示例配置（名称可按现有配置规范调整）：

```json
{
  "PermissionDiscovery": {
    "ApiUrl": "https://api.example.com/internal/permissions",
    "PageUrl": "https://frontend.example.com/assets/permissions.json"
  }
}
```

Worker 读取失败时必须中止本次同步；不能把读取失败当成空清单，否则可能错误停用既有 Rights。

### 2.4 API Version 共享 Right

用户已确认：不同 API Version 的同一 Method + 同一路由共用同一个 Right。

例如：

| 原始 Endpoint | `resource_type` | `resource_identifier` | `http_method` |
| --- | --- | --- | --- |
| GET `/api/v1/funds` | `api` | `/api/funds` | `GET` |
| GET `/api/v2/funds` | `api` | `/api/funds` | `GET` |
| POST `/api/v1/funds` | `api` | `/api/funds` | `POST` |
| GET `/api/v1/funds/{id:int}` | `api` | `/api/funds/{id}` | `GET` |

规范化时去掉版本段（如 `v1`、`v2`、`v{version:apiVersion}`），保留 `/api` 及其他真实路由段。

### 2.5 Rights 同步边界

- 新发现：Insert。
- 已存在：更新定义元数据。
- 不再发现：停用，不删除。
- 不修改 RoleRights / UserRights。
- 同步必须幂等。
- API 或 PAGE 来源读取失败：本次同步失败，不停用该来源的既有 Rights。

## 3. Phase 2 总体步骤

| Phase | 内容 | 状态 |
|---|---|---|
| 2.1 | API Endpoint Discovery + `/internal/permissions` | 已给出初版，需按 Phase 2.3 规范验证 |
| 2.2 | Angular Page Discovery + `assets/permissions.json` | 已给出初版思路和脚本，需按 Phase 2.3 规范修正及验证 |
| 2.3 | Permission Naming 规则统一（Route-based Right Naming） | **已确定（见第 3.1 节）** |
| 2.4 | Worker 读取 API URL 和 Angular Manifest URI | 设计已确定，未实现 |
| 2.5 | Worker 同步 Rights 表 | 未实现 |
| 2.6 | API Dynamic Authorization | 未实现 |
| 2.7 | Angular Dynamic Right Guard | 未实现 |
| 2.8 | Sidebar 按 PAGE Rights 过滤 | 未实现 |
| 2.9 | Integration Testing | 未实现 |

---

## 3.1 Phase 2.3 正式规范 — Route-based Right Naming

建议统一采用 **Route-based Right Naming**，不再生成独立的业务 Code，直接使用标准化后的 Route 作为 `resource_identifier`。本规范为 Phase 2.3 的正式 Naming Convention，后续 2.1 和 2.2 的 Discovery 都按照它输出。

### API Right 命名规则

**唯一标识：**

```plaintext
resource_type + resource_identifier + http_method
```

规则：

1. `resource_type` 固定为 `api`。
2. `resource_identifier` 使用 API Route Template。
3. 移除 API Version 段，例如 `v1`、`v2`。
4. 保留 `/api` 和其他 Route Group 路径。
5. 路由参数保留名称，去掉约束。
6. `http_method` 使用大写 HTTP Method。

示例：

| 原始 Endpoint | `resource_identifier` | `http_method` |
| --- | --- | --- |
| `/api/v1/funds` | `/api/funds` | `GET` |
| `/api/v2/funds` | `/api/funds` | `GET` |
| `/api/v1/funds` | `/api/funds` | `POST` |
| `/api/v1/funds/{id:int}` | `/api/funds/{id}` | `GET` |
| `/api/v1/admin/cache` | `/api/admin/cache` | `DELETE` |

### PAGE Right 命名规则

**唯一标识：**

```plaintext
resource_type + resource_identifier
```

规则：

1. `resource_type` 固定为 `page`。
2. `resource_identifier` 直接使用 Angular 完整 Route Path。
3. 必须以 `/` 开头。
4. 保留父子 Route 的完整路径。
5. 动态参数保留 Route Template。
6. 不转换为下划线命名。
7. `http_method` 固定为 `NULL`。

示例：

| Angular Route | `resource_identifier` |
| --- | --- |
| `dashboard/fund-overview` | `/dashboard/fund-overview` |
| `dashboard/platform-overview` | `/dashboard/platform-overview` |
| `orbios-data-management/funds` | `/orbios-data-management/funds` |
| `funds/:id` | `/funds/:id` |
| `workers` | `/workers` |

### 统一规则对照

| 属性 | API Right | PAGE Right |
| --- | --- | --- |
| `resource_type` | `api` | `page` |
| `resource_identifier` | API Route Template | Angular Route Path |
| `http_method` | `GET` / `POST` / `PUT` / `DELETE` 等 | `NULL` |
| API Version | 移除 | 不适用 |
| 参数 | `{id}` | `:id` |
| 唯一标识 | 三字段组合 | Type + Resource，Method 为 NULL |

### 最终设计原则

- 不再生成 `API_GET_FUNDS` 这种独立 Code。
- 不再生成 `orbios_dashboard_fund_overview` 这种 PAGE 标识。
- Route 是唯一来源。
- 不同 API Version 的同一 Endpoint 共用 Right。
- 不同 HTTP Method 是不同 API Right。
- 不同 PAGE URL 默认是不同 PAGE Right。
- Worker 通过组合字段匹配现有 Rights。

---

# 4. Phase 2.1 — API Endpoint Discovery

## 4.1 现有 WebApi Route 注册方式

Program.cs 显示类似：

```csharp
var v1Routes = app.NewVersionedApi()
    .MapGroup("/api/v{version:apiVersion}")
    .HasApiVersion(new ApiVersion(1, 0));

v1Routes.ConfigureRoutes();
```

`Routes.cs` 通过 RouteGroupBuilder 注册：

```csharp
public static void ConfigureRoutes(
    this RouteGroupBuilder routeGroup)
{
    routeGroup.MapGet("/status", ...);

    routeGroup.MapAdminApi();

    routeGroup.MapGroup("/auth")
        .MapAuthApi()
        .WithTags(AuthTag);

    routeGroup.MapGroup("/funds")
        .MapFundsApi()
        .WithTags(FundsTag)
        .RequireAuthorization("AccessAllowedPolicy");
}
```

因此 Discovery 应读取 ASP.NET Core 最终生成的 `RouteEndpoint`，不应扫描 `Routes.cs` 源代码。

## 4.2 文件位置建议

```text
Aero.Application/
└── Authorization/
    └── PermissionDefinition.cs

Aero.WebApi/
└── Authorization/
    └── ApiEndpointDiscovery.cs
```

说明：`ApiEndpointDiscovery` 依赖 `Microsoft.AspNetCore.Routing`，因此放在 `Aero.WebApi`，避免把 Web 框架依赖引入 `Aero.Application`。

`PermissionDefinition.cs`：

```csharp
namespace Aero.Application.Authorization;

public sealed record PermissionDefinition(
    string ResourceType,
    string ResourceIdentifier,
    string? HttpMethod
);
```

## 4.3 Discovery 实现（按 Phase 2.3 规范）

以下是对齐 Route-based Right Naming 后的核心逻辑。实际合并前需要检查 `using`、项目引用以及当前 .NET 11 编译情况。

```csharp
using Aero.Application.Authorization;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System.Text.RegularExpressions;

namespace Aero.WebApi.Authorization;

public sealed partial class ApiEndpointDiscovery
{
    private const string ApiPrefix = "/api/";

    // 位于 /api 下但不需要权限管控的基础设施路由（如健康检查/状态页）
    private static readonly string[] ExcludedPaths =
    [
        "/api/status",
        "/api/health"
    ];

    public IReadOnlyCollection<PermissionDefinition> Discover(
        IEnumerable<EndpointDataSource> dataSources)
    {
        return dataSources
            .SelectMany(source => source.Endpoints)
            .OfType<RouteEndpoint>()
            .SelectMany(endpoint =>
            {
                var metadata = endpoint.Metadata
                    .GetMetadata<IHttpMethodMetadata>();

                // 目前仅管控显式 HTTP Method 的 Endpoints（跳过无 IHttpMethodMetadata 或 HttpMethods 为空的 Map / MapFallback）
                if (metadata is null || metadata.HttpMethods.Count == 0)
                    return Enumerable.Empty<PermissionDefinition>();

                // 跳过匿名端点（如 login、public endpoints）
                if (endpoint.Metadata.GetMetadata<IAllowAnonymous>() is not null)
                    return Enumerable.Empty<PermissionDefinition>();

                var resourceIdentifier = NormalizeResource(
                    endpoint.RoutePattern.RawText);

                if (IsExcluded(resourceIdentifier))
                    return Enumerable.Empty<PermissionDefinition>();

                return metadata.HttpMethods.Select(method =>
                    new PermissionDefinition(
                        ResourceType: "api",
                        ResourceIdentifier: resourceIdentifier,
                        HttpMethod: method.ToUpperInvariant()
                    ));
            })
            .DistinctBy(x => (x.ResourceType, x.ResourceIdentifier, x.HttpMethod))
            .OrderBy(x => x.ResourceIdentifier)
            .ThenBy(x => x.HttpMethod)
            .ToArray();
    }

    private static bool IsExcluded(string resourceIdentifier)
    {
        // 只发现 /api/* 下的业务端点（自动排除 /internal/permissions、OpenAPI/Swagger、根路径 health 等）
        if (!resourceIdentifier.StartsWith(ApiPrefix, StringComparison.OrdinalIgnoreCase))
            return true;

        return ExcludedPaths.Any(excluded =>
            resourceIdentifier.Equals(excluded, StringComparison.OrdinalIgnoreCase)
            || resourceIdentifier.StartsWith(excluded + "/", StringComparison.OrdinalIgnoreCase));
    }

    private static string NormalizeResource(string? route)
    {
        if (string.IsNullOrWhiteSpace(route))
            return "/";

        var segments = route
            .Split('/', StringSplitOptions.RemoveEmptyEntries)
            .Where(segment => !IsApiVersionSegment(segment))
            .Select(NormalizeSegment);

        var resource = "/" + string.Join("/", segments);

        return resource == "/" ? resource : resource.TrimEnd('/');
    }

    // 移除 API Version 段（如 v1、v2、v{version:apiVersion}）
    private static bool IsApiVersionSegment(string segment) =>
        segment.StartsWith("v{version", StringComparison.OrdinalIgnoreCase)
        || ApiVersionRegex().IsMatch(segment);

    // 路由参数保留名称与花括号，去掉约束（如 {id:int} → {id}）
    private static string NormalizeSegment(string segment)
    {
        if (segment.StartsWith('{') && segment.EndsWith('}'))
        {
            var inner = segment[1..^1].Split(':', 2)[0];
            return "{" + inner + "}";
        }

        return segment;
    }

    [GeneratedRegex(@"^v\d+(\.\d+)?$", RegexOptions.IgnoreCase)]
    private static partial Regex ApiVersionRegex();
}
```

## 4.4 WebApi 注册 Discovery URL

在 `Aero.WebApi/Program.cs` 中，`builder.Build()` 之前注册：

```csharp
builder.Services.AddSingleton<ApiEndpointDiscovery>();
```

在业务 Routes 注册完成后增加：

```csharp
app.MapGet(
    "/internal/permissions",
    (ApiEndpointDiscovery discovery) =>
        Results.Ok(discovery.Discover(app.DataSources))
).RequireAuthorization();
```

说明：

- `app.DataSources` 是 WebApi Host 的 Endpoint DataSources。
- Discovery 在 HTTP 请求时读取，因此业务 Routes 必须先完成注册。
- `MapGroup()`、嵌套 Group、Extension Method 注册的 HTTP Endpoints 都应能被发现。
- `/internal/permissions` 本身、`/api` 以外的路由（如 OpenAPI/Swagger、根路径 health check）以及标记了 `IAllowAnonymous` 的端点（如 login）均自动排除；位于 `/api` 下的 `/api/status`、`/api/health` 等基础设施路由通过 `ExcludedPaths` 显式排除。
- 目前仅管控显式 HTTP Method 的 Endpoints：无 `IHttpMethodMetadata` 或 `HttpMethods` 为空的 `Map()` / `MapFallback()` 显式跳过，不生成 Right。
- ❓上述 `.RequireAuthorization()` 只是保护端点的初步方式。后续需要按 Worker 实际身份认证方式确定具体策略，不能假设 Worker 已经可以访问。
- 如果 API 有多个 DataSource，全部读取并合并。

## 4.5 Phase 2.1 验收

- [ ] 能发现 `Routes.cs` 注册的 HTTP Endpoints。
- [ ] 能发现嵌套 `MapGroup` 和 Extension Methods 内的 Endpoints。
- [ ] 能发现 GET、POST、PUT、DELETE 等 HTTP Methods，且 `httpMethod` 统一为大写。
- [ ] `resourceType` 固定为 `api`。
- [ ] API Version 段（如 `v1`、`v2`、`v{version:apiVersion}`）已移除，不同版本共用同一 Right。
- [ ] 保留 `/api` 及其他 Route Group 路径。
- [ ] `{id:int}` 等 Route Constraint 已去掉，保留参数名（如 `{id}`）。
- [ ] 不生成独立的业务 `code`。
- [ ] Discovery URL 不会发现自己。
- [ ] 已排除 `AllowAnonymous` 端点、`/api` 以外路由（Swagger/OpenAPI、health）以及 `/api/status` 等非业务端点。
- [ ] JSON 字段与 `PermissionDefinition`（`resourceType`、`resourceIdentifier`、`httpMethod`）一致。
- [ ] 使用真实 API 请求验证返回结果。

示例请求：

```powershell
Invoke-RestMethod `
  -Uri "https://localhost:<port>/internal/permissions" `
  -Method Get
```

注意：`NormalizeResource` 会保留 `/api`，移除版本段，并去掉路由参数约束，例如 `/api/v1/funds/{id:int}` → `/api/funds/{id}`。运行时鉴权（Phase 2.6）必须对匹配到的 `RoutePattern` 调用同一个规范化函数，通过 `(resourceType, resourceIdentifier, httpMethod)` 三字段组合匹配。

---

# 5. Phase 2.2 — Angular Page Discovery

## 5.1 现有 Angular 项目

从截图确认：

- Angular `21.2.26`
- TypeScript `5.9.3`
- 使用 Angular CLI / `@angular/build`
- `package.json` 当前 scripts 包含 `start`、`build`、`watch`、`ci-build` 等。
- 没有看到 `tsx` 或 `ts-node`。
- TypeScript 已在 devDependencies 中，因此优先不增加新依赖。

## 5.2 现有 Route 结构

主路由 `src/app/app.routes.ts` 使用：

```typescript
export const routes: Routes = [
  {
    path: '',
    children: [
      {
        path: '',
        component: HomeComponent,
        pathMatch: 'full'
      },
      {
        path: 'data-quality',
        loadChildren: () =>
          import('./orbios-data-quality/orbios-data-quality.routes')
            .then(m => m.ORBIOS_DATA_QUALITY_ROUTES)
      },
      {
        path: 'orbios-listed',
        loadChildren: () =>
          import('./orbios-listed/orbios-listed.routes')
            .then(m => m.ORBIOS_LISTED_ROUTES)
      }
    ]
  }
];
```

Feature Routes 也有嵌套 `children`、`loadComponent`、`canActivate` 和既有 `data.requiredRight`。

## 5.3 Page Discovery 规则

| Route 特征 | 处理 |
|---|---|
| `component` | 生成 PAGE Right |
| `loadComponent` | 生成 PAGE Right |
| `children` | 递归 |
| `loadChildren` | 递归读取 Lazy Route 文件 |
| `redirectTo` | 不生成 |
| 空 path | 不独立生成，继承父 Path |
| `:id` | 保留为 Route Template |
| `**` | 暂不生成 |
| 重复完整 Path | 去重 |

示例（`resourceType` 固定为 `page`，`httpMethod` 固定为 `null`，不转换为下划线命名，不生成独立 `code`）：

| Angular Route | `resourceIdentifier` |
| --- | --- |
| `dashboard/fund-overview` | `/dashboard/fund-overview` |
| `dashboard/platform-overview` | `/dashboard/platform-overview` |
| `orbios-data-management/funds` | `/orbios-data-management/funds` |
| `funds/:id` | `/funds/:id` |
| `workers` | `/workers` |

空 path 但具有 Component 的首页是否生成 `/`，需要结合项目实际首页权限需求确认。

## 5.4 生成文件

目标：

```text
aero.angular/
├── scripts/
│   └── generate-permissions.mjs
└── src/
    └── assets/
        └── permissions.json
```

Angular Build 之前生成 JSON，部署后 Worker 可通过静态 URI 读取，例如：

```text
https://frontend.example.com/assets/permissions.json
```

具体 URL 受 Angular 部署 base path / 静态文件配置影响，Worker 配置中应使用实际部署地址。

## 5.5 实现策略

已讨论优先使用 TypeScript Compiler API 做静态 AST Discovery，避免在 Node 环境真正执行 Angular Component、Provider 或整个 Angular 应用。

`typescript` 已存在于 devDependencies，不需要新增 `tsx` / `ts-node`。

### 重要：此前脚本只是初版，不应未经修正直接作为最终实现

此前给出的 `generate-permissions.mjs` 有一个需要先修正的问题：`getLazyRoute()` 通过遍历表达式寻找最后一个 PropertyAccess 名称的做法，可能把 `.then` 识别为导出名，而不是 `m.ORBIOS_DATA_QUALITY_ROUTES`。因此可能无法正确递归 Lazy Routes。

正式实现应明确解析以下结构：

```typescript
loadChildren: () =>
  import('./feature/feature.routes')
    .then(m => m.FEATURE_ROUTES)
```

提取：
- import path：`./feature/feature.routes`
- export name：`FEATURE_ROUTES`

建议使用 AST 明确定位 `.then()` 的 callback，并读取 callback 中 `m.FEATURE_ROUTES` 的 PropertyAccessExpression。

此外还应检查：
- `loadChildren` 是不是支持的静态 dynamic import 形式。
- 相对路径解析是否正确。
- Route 文件是否导出 `const ROUTES: Routes` 数组。
- 多层 Lazy Routes 是否递归。
- 同一 Lazy Route 文件是否避免重复扫描。
- `children` 是否为直接数组字面量。
- spread / 外部变量 / 函数动态构造 Routes 是否存在；初版不支持，若项目没有这些用法无需扩展。

## 5.6 package.json scripts

此前建议增加：

```json
{
  "scripts": {
    "generate:permissions": "node scripts/generate-permissions.mjs",
    "build": "npm run generate:permissions && ng build",
    "watch": "npm run generate:permissions && ng build --watch --configuration development",
    "ci-build": "npm run generate:permissions && ng build --configuration=production"
  }
}
```

实际修改时要保留 package.json 现有其他 scripts。

说明：`watch` 这样写只会在启动 watch 前生成一次 JSON；如果开发期间 Route 文件会变化，需要额外处理 watch 重新生成，或先接受仅在 build 时生成。最小实现可先只接入 `build` 和 `ci-build`。

## 5.7 Phase 2.2 验收

- [ ] 从 `app.routes.ts` 开始扫描。
- [ ] 能递归读取所有静态 `children`。
- [ ] 能递归读取所有 `loadChildren` Lazy Route。
- [ ] 能识别 `component` / `loadComponent` 页面。
- [ ] 不为 redirect 生成 Right。
- [ ] 能正确组合父子 Route Path。
- [ ] 能正确处理空 path。
- [ ] 参数 Route 保留 `:id` 等模板参数。
- [ ] 重复 Path 只生成一个 Right。
- [ ] 输出符合 Phase 2.3 规范：`resourceType` 为 `page`，`resourceIdentifier` 以 `/` 开头且保留完整路径与 `:id` 参数，不转为下划线命名，`httpMethod` 为 `null`。
- [ ] 输出 `src/assets/permissions.json`。
- [ ] `npm run build` 能自动生成 Manifest。
- [ ] 实际检查生成的 PAGE 列表与应用页面一致。

---

# 6. Worker 读取设计（Phase 2.4）

Worker 不直接访问另一个进程的 `EndpointDataSource`，也不需要引用 WebApi 的运行时对象。

Worker 使用 `HttpClient` 读取两个 URI：

```csharp
var apiPermissions =
    await httpClient.GetFromJsonAsync<List<PermissionDefinition>>(
        options.ApiUrl, cancellationToken);

var pagePermissions =
    await httpClient.GetFromJsonAsync<List<PermissionDefinition>>(
        options.PageUrl, cancellationToken);
```

合并：

```csharp
var permissions = apiPermissions!
    .Concat(pagePermissions!)
    .ToList();
```

生产实现必须处理：
- HTTP 非成功状态。
- 超时 / 网络错误。
- JSON 解析错误。
- 返回 `null` 或空清单的情况。
- 任意一个来源失败时不执行可能导致停用 Rights 的同步。

建议在 Worker 配置中分别提供 API URL 和 PAGE Manifest URL。两个来源可以独立部署。

## 7. 后续运行时鉴权方向

### API

- 通过当前请求匹配到的 Endpoint + HTTP Method 得到 API Right。
- 根据当前用户有效 Rights 进行检查。
- 不使用 `[RequireRight]`。
- 不用请求中的具体参数值匹配，而是使用 Route Template。

### Angular

- 从后端取得当前用户有效 PAGE Rights。
- Guard 根据当前 Route Path 对应的生成 Right 判断是否允许访问。
- Sidebar 使用静态菜单配置，根据 PAGE Rights 过滤。
- 不需要再手工维护第二份 Permission Definition。

以上不属于 Phase 2.1 / 2.2 的实现范围。

---

# 8. 当前下一步

1. 在 WebApi 按 Phase 2.3 规范运行 Phase 2.1，取得 `/internal/permissions` 实际 JSON。
2. 修正 Angular AST 脚本的 Lazy Route export 解析，并按 Phase 2.3 规范输出。
3. 执行 `npm run generate:permissions`，检查 `permissions.json`。
4. 两份 Manifest 验收后进入 Phase 2.4：Worker 通过 URI 读取并按组合字段匹配现有 Rights。
5. **待决项（阻塞 Phase 2.4）**：确定 Worker 访问 `/internal/permissions` 的认证方式（不能假设 Worker 已通过现有 `.RequireAuthorization()`）。

## 9. 约束与原则

- 保持最小实现。
- 不重新设计 Phase 1 已完成的 Rights 表。
- 不更换现有 Authentication。
- 不增加 `[RequireRight]`。
- 不要求 Angular `data.right`。
- 不维护手工 Permission Catalog。
- Worker 只负责读取、合并和同步 Permission Definitions，不负责用户或角色授权。
- 不删除 Rights，不改动用户 / 角色授权关系。
- 先验证实际输出，再增加必要复杂度。


