# Conventions — KaiEduMarket

Stack: [architecture.md](architecture.md) section 2 (.NET 10, Mediator, EF Core, Dapper, PostgreSQL 18, Next.js 16, React + Vite, Tailwind + shadcn/ui, Turborepo + pnpm). Names come from the Code column of [domain-glossary.md](domain-glossary.md). Card code format: `KAI-<number>`. Quality targets: NFR-16 in [prd.md](prd.md).

## 1. Naming

**Glossary to code:** the Code column is the only source. Display names appear only in UI copy and documents, never in identifiers.

| Target | Rule | From glossary Code | Result |
|---|---|---|---|
| C# type, enum member, property | PascalCase | `OrderItem`, `PendingApproval` | `class OrderItem`, `CourseStatus.PendingApproval` |
| C# local, parameter / TS variable, property | camelCase | `OrderItem` | `orderItem` |
| DB table | snake_case, plural | `OrderItem` | `order_items` |
| DB column, foreign key | snake_case, `<entity>_id` | `OrderItem` | `order_item_id` |
| Enum stored in DB | Text holding the Code name | `OnHold` | `'OnHold'` |
| API route segment | kebab-case, plural | `OrderItem` | `/api/v1/order-items` |
| JSON field, query parameter | camelCase | `OrderCode` | `orderCode`, `pageNumber` |
| `errorCode` | UPPER_SNAKE_CASE | | `ORDER_NOT_FOUND` |

Codes that are literal strings (`apps/web`, `Stripe-Signature`) are used verbatim. A name not in the glossary is added to the glossary first.

### Backend

| Item | Rule | Correct | Incorrect |
|---|---|---|---|
| File | One type per file, named after the type | `CreateCourseCommandHandler.cs` | `Handlers.cs` |
| Namespace | `KaiEduMarket.{Layer}.{Module}` | `KaiEduMarket.Application.Course` | `Application.Courses.Stuff` |
| Command / handler / validator | `{Verb}{Entity}Command`, `{Command}Handler`, `{Command}Validator` | `CreateCourseCommand`, `CreateCourseCommandHandler`, `CreateCourseCommandValidator` | `CourseCreator`, `CourseService` |
| Query | `Get{Entity}Query`, `Get{Entity}ListQuery` | `GetCoursesListQuery` | `CourseListQuery` |
| Domain event | `{Entity}{PastTenseVerb}Event` | `OrderPaidEvent` | `PayOrderEvent` |
| Repository | `I{Aggregate}Repository` in Application, implementation in Infrastructure | `ICourseRepository` | `CourseRepo` |
| Exception | `{Entity}{ErrorType}Exception` | `CourseNotFoundException` | `BadCourseError` |
| Method, local, field | PascalCase method, camelCase local, `_camelCase` private field | `Publish()`, `orderItem`, `_clock` | `publish_course()`, `Order1` |
| Async method | `Async` suffix, takes a `CancellationToken` | `SaveAsync(ct)` | `Save()` returning `Task` |
| Test | `{Behavior}_{Condition}_{Result}` | `Handle_CourseWithoutLessons_ThrowsCourseHasNoLessonsException` | `Test1` |
| Table, column, index | See table above; index `ix_{table}_{columns}`, unique `ux_{table}_{columns}`; timestamps `created_at` (UTC `timestamptz`); money `*_amount numeric(12,2)` in EUR | `ux_enrollments_student_id_course_id` | `tblEnrollment`, `CreatedDate` |
| Endpoint | `/api/v1/{plural-entity}`; actions as sub-resources; no verbs in the path | `POST /api/v1/orders/{orderId}/resolution` | `GET /api/v1/getOrder?id=1` |

### Frontend

| Item | Rule | Correct | Incorrect |
|---|---|---|---|
| React component file | PascalCase `.tsx`, one exported component | `CourseCard.tsx` | `course-card.tsx` |
| Hook | `use` + PascalCase, in `use*.ts` | `useCart.ts` | `cartHook.ts` |
| Other file, folder | kebab-case | `parse-problem.ts` | `ParseProblem.ts` |
| Route folder | Next.js route syntax | `app/courses/[slug]/page.tsx` | `app/CourseDetail/index.tsx` |
| Type, interface | PascalCase, no `I` prefix | `CourseDetail` | `ICourseDetail` |
| Variable, function | camelCase; booleans start with `is`, `has`, `can` | `isPublished` | `published_flag` |
| Constant | UPPER_SNAKE_CASE only for true constants | `MAX_VIDEO_BYTES` | `maxVideoBytes` for a constant |
| Test file | Next to the source, `*.test.ts(x)` | `CourseCard.test.tsx` | `tests/test1.tsx` |

### Git

| Item | Rule | Correct | Incorrect |
|---|---|---|---|
| Branch | `{type}/KAI-<number>-{kebab-slug}`; type is `feature`, `fix`, `chore`, `docs`, `refactor` or `test` | `feature/KAI-123-student-registration` | `my-branch`, `feature/student-registration` |
| Commit | `KAI-<number>: {imperative summary}`, at most 72 characters | `KAI-123: add student registration API` | `fixed stuff` |

**Abbreviations:** only `Id`, `Dto`, `Url`, `Api`, `Ui`, `Db`, `Sql`, `Json`, `Http`, `Hls`, `Sas`. Everything else is spelled out (`quantity`, not `qty`; `configuration`, not `cfg`).

## 2. Directory structure

### Backend

```text
backend/
  src/
    KaiEduMarket.Domain/          # one folder per module: Entities, ValueObjects, Events, Exceptions
    KaiEduMarket.Application/     # {Module}/Commands/{UseCase}/, {Module}/Queries/{UseCase}/, interfaces
    KaiEduMarket.Infrastructure/  # Persistence/ (AppDbContext, Configurations/{Module}), Queries/{Module}/ (Dapper),
                                  # Identity/, Payments/ (Stripe), Storage/ (Blob), Email/ (Resend), Jobs/, Migrations/
    KaiEduMarket.Api/             # {Module}Endpoints.cs, Program.cs, Middleware/
  tests/
    KaiEduMarket.Application.UnitTests/    # Application and Domain tests, folder per module
    KaiEduMarket.Api.IntegrationTests/
```

Modules (folder names) are `Course`, `Instructor`, `Video`, `Cart`, `Coupon`, `Order`, `Payment`, `Enrollment`, `Revenue`, `Identity`, `Notification`, `Platform`. A use case folder holds its command, handler and validator together. Each layer may depend only inward: Api and Infrastructure on Application, Application on Domain, Domain on nothing.

### Frontend

```text
frontend/
  apps/
    web/             # Next.js: app/ (routes), components/, lib/, proxy.ts
    admin/           # React + Vite: src/routes/, src/features/{module-kebab}/, src/components/
  packages/
    api-client/      # generated by @hey-api/openapi-ts, never edited by hand
    ui/              # design tokens (ux.md section 4) and shadcn/ui components
  e2e/               # end-to-end tests
```

## 3. Coding style

Tool configuration is the rule; `dotnet format --verify-no-changes`, `pnpm lint`, `pnpm typecheck` and `pnpm format:check` must pass.

### Backend

`Directory.Build.props`:
```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  <AnalysisLevel>latest-recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
</PropertyGroup>
<ItemGroup>
  <AdditionalFiles Include="$(MSBuildThisFileDirectory)BannedSymbols.txt" />
  <PackageReference Include="Microsoft.CodeAnalysis.BannedApiAnalyzers" PrivateAssets="all" />
</ItemGroup>
```

`BannedSymbols.txt` (use `TimeProvider`, never the clock directly):
```text
P:System.DateTime.Now;Use TimeProvider
P:System.DateTime.UtcNow;Use TimeProvider
P:System.DateTimeOffset.UtcNow;Use TimeProvider
M:System.Console.WriteLine(System.String);Use ILogger
```

`.editorconfig`:
```ini
root = true
[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
[*.cs]
indent_size = 4
csharp_style_namespace_declarations = file_scoped:error
dotnet_style_qualification_for_field = false:error
dotnet_naming_rule.private_fields.severity = error
dotnet_naming_rule.private_fields.symbols = private_fields
dotnet_naming_rule.private_fields.style = underscore_camel
dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private
dotnet_naming_style.underscore_camel.required_prefix = _
dotnet_naming_style.underscore_camel.capitalization = camel_case
[*.{ts,tsx,json,css,md}]
indent_size = 2
```

### Frontend

`tsconfig.base.json` (compiler options): `"strict": true`, `"noUncheckedIndexedAccess": true`, `"noImplicitReturns": true`.

`eslint.config.js` (flat config) must include: `typescript-eslint` strict, `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`, and the rules
```js
{ rules: {
  "no-console": "error",
  "no-debugger": "error",
  "@typescript-eslint/no-explicit-any": "error",
  "@typescript-eslint/no-floating-promises": "error",
  "no-restricted-imports": ["error", { patterns: ["**/api-client/src/*"] }],
  "no-restricted-properties": ["error",
    { object: "localStorage", property: "setItem", message: "Tokens never go in localStorage" }]
} }
```

`.prettierrc`: `{ "semi": true, "singleQuote": false, "trailingComma": "all", "printWidth": 100 }`. Styling uses Tailwind classes and `packages/ui` tokens only; no hex colors in components.

## 4. Error handling

### Backend

- Domain rule broken → throw `{Entity}{ErrorType}Exception` (derives from `DomainException`). Validation of input → `{Command}Validator` through the Mediator pipeline. Never return `null` or a status code to signal failure from a handler.
- One exception middleware in Api maps everything to RFC 7807 ProblemDetails with extensions `errorCode` (UPPER_SNAKE_CASE), `errors` (field → messages, 400 only) and `correlationId`. Unexpected errors return 500 with no message or stack trace.

| Situation | Status | `errorCode` example |
|---|---|---|
| Invalid input | 400 | `VALIDATION_FAILED` |
| Not signed in / not allowed | 401 / 403 | `UNAUTHORIZED` / `FORBIDDEN` |
| Not found | 404 | `COURSE_NOT_FOUND` |
| State conflict (already bought, Order changed meanwhile) | 409 | `COURSE_ALREADY_OWNED` |
| Rate limit | 429 | `RATE_LIMITED` |
| Unexpected | 500 | `INTERNAL_ERROR` |

- Stripe webhook answers 200, 400 or 500 as defined in architecture (`Payment` module).
- A `catch` block must rethrow, translate to a typed exception, or log with context (`ILogger`, includes `OrderCode` or the entity id) and stop the operation. An empty `catch`, a swallowed exception or a 200 response on failure is forbidden.
- Outbox handlers log the failure and leave the message unprocessed so it is retried; they never mark it processed on failure.

### Frontend

- Every API error is parsed once by `parseProblem()` in `lib/parse-problem.ts`; field errors go under the field, other errors use a toast or banner (ux.md section 5). Components never show `errorCode`.
- Each route segment has an `error.tsx` (Next.js) or an error boundary (React Vite). `catch {}` with an empty body is forbidden.

## 5. Testing

### Backend

| Rule | Standard |
|---|---|
| Frameworks | xUnit with its built-in `Assert` only (no FluentAssertions or other assertion library); NSubstitute for mocks; real PostgreSQL through Testcontainers for integration |
| Structure | Arrange, Act, Assert separated by blank lines and marked with `// Arrange`, `// Act`, `// Assert` |
| Mocking | Mock only interfaces at the boundary: `ICourseRepository` and other repositories, `IPaymentGateway`, `IEmailSender`, `TimeProvider`. Never mock Domain types or `AppDbContext` |
| Domain tests | No mocks; every aggregate invariant has a test (for example a Course with no Lesson cannot be submitted) |
| Handler tests | Each command handler has at least one success and one failure test |
| Data | Test builders in `Builders/`, time through a fake `TimeProvider` |

### Frontend

Vitest and Testing Library for components and hooks that contain logic; `parseProblem()` and form validation are always tested. Playwright for end-to-end tests.

### Minimum coverage (NFR-16)

| Level | Minimum | Must cover |
|---|---|---|
| Unit | Line coverage 70% for Domain and Application, checked in CI | Every invariant and handler; Revenue share and Balance rules |
| Integration | Present for each item | Checkout, Course CRUD, Webhook race (NFR-04), Outbox to Enrollment, 401/403 on each protected endpoint group (NFR-08), Video access without Enrollment (NFR-21) |
| End to end | Present for each item | Buy a Course with the Stripe test card, sign in, publish a Course, learn a Lesson |

A bug fix starts with a test that reproduces the bug: it fails before the fix and passes after.

## 6. Absolute prohibitions

| # | Prohibited |
|---|---|
| P1 | Business logic outside Domain and Application: in an endpoint, in Infrastructure, or in a React component |
| P2 | Domain or Application referencing Infrastructure, EF Core, Dapper or the Stripe SDK (dependency direction) |
| P3 | Reusing write entities in a query, using Dapper in a command, or building SQL by string concatenation |
| P4 | A write handler reading or joining another module's tables |
| P5 | Business names in code, UI or documents that differ from the glossary, including the "Do NOT call it" words (for example `New` or `Completed` for an Order status) |
| P6 | A secret in the repository, in configuration files, in logs, or logging a token, a password or a Stripe payload |
| P7 | Authorization only in the UI; every protected API checks role, ownership or Enrollment itself |
| P8 | Marking an Order Paid anywhere except the verified Stripe webhook path and Order resolution by an Admin |
| P9 | Doing Enrollment, Revenue share or email inline instead of through `OutboxMessage` |
| P10 | Silent failure: an empty `catch`, a swallowed exception, or a success response on error |
| P11 | A Video file, playlist, segment or key reachable without the access check |
| P12 | Frontend calling the database or storage directly, hand-editing `packages/api-client`, or storing tokens in `localStorage` |
| P13 | Editing a migration that was already applied, or a migration that breaks the running code without a written plan |
