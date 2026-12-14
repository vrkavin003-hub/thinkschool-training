# Day 1 — Hello in two languages

- [C# source](hello-cs/Program.cs)
- [TypeScript source](hello-ts/hello.ts)

## C#

Full [Program.cs](hello-cs/Program.cs):

```csharp
Console.WriteLine("Hello, Kavin V");
```

Actual Windows PowerShell run from `day-1/hello-cs`:

```text
> dotnet --version
10.0.404
> dotnet run
Hello, Kavin V
Exit code: 0
```

The .NET host trace confirmed that this run loaded `Microsoft.NETCore.App` **10.0.16**.

## TypeScript

Full [hello.ts](hello-ts/hello.ts):

```typescript
console.log("Hello, Kavin V");
```

Actual Windows PowerShell run from `day-1/hello-ts`:

```text
> node --version
v24.14.1
> node hello.ts
Hello, Kavin V
Exit code: 0
```

## Runtime comparison

| Topic | C# and .NET | TypeScript and Node 24 |
| --- | --- | --- |
| Project setup | [hello-cs.csproj](hello-cs/hello-cs.csproj) tells the .NET build tools to create an executable targeting `net10.0`. The SDK supplies the C# compiler and build tools used by `dotnet run`. | This file has no imports, dependencies, or type annotations. Node can execute it directly, so it needs no `package.json`, `tsconfig.json`, or separate compilation step. |
| Execution | The SDK compiles C# into an assembly containing intermediate language (IL). The .NET runtime loads the assembly and normally JIT-compiles the IL into machine code as needed. | Node 24 can strip erasable type syntax before running the resulting JavaScript. This file is already valid JavaScript, so there are no types to strip. |

Node's default TypeScript support does no type checking and ignores `tsconfig.json`. Syntax that needs emitted JavaScript, such as enums, needs an additional transform. `.tsx` files are unsupported by the built-in loader. [Node 24 TypeScript documentation](https://nodejs.org/docs/latest-v24.x/api/typescript.html#type-stripping) · [.NET managed execution](https://learn.microsoft.com/en-us/dotnet/standard/managed-execution-process)

## Reflection

I was surprised that both programs printed exactly the same line even though the commands do different work. `dotnet run` builds the C# project before launching it. Node 24 can run this `.ts` file in one step because its contents already run as JavaScript.

## Verification checklist

- [x] Both full source files and their direct links are included.
- [x] The C# project targets .NET 10 and runs with `dotnet run`.
- [x] Node 24 runs `hello.ts` directly with `node hello.ts`.
- [x] Both runs print exactly `Hello, Kavin V` and exit with code `0`.
- [x] The commands, runtime versions, and console output are recorded.
- [x] The comparison explains setup, execution, and the limits of native TypeScript support.
