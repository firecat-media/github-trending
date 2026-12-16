# Passenger

**Debugger, profiler and Hot Reload, built in.** The free IDE for C# and .NET: step back from any stop through what led
to it, read every line's values, change the code while it runs, see where the time and memory go, query and edit your
databases, watch your XAML take shape as you type, and debug every service of a compose file or an Aspire app. Your
coding agent can use all of it too. Built on .NET 11, it reads C# 15 and steps runtime async as written
([.NET 11](#net-11-and-c-15)). Free and open source under MIT, for Windows, macOS and Linux ([installing](#installing)),
in English and ten more languages ([your language](#in-your-language)).

   Website  •
   Download  •
   What's new in 0.5.7  •
   What it does  •
   Installing  •
   Your coding agent  •
   Building  •
   Contributing 

Tools like these are usually found in paid IDEs or add-ons. In Passenger they are part of the IDE, free and open source
under MIT, for work and personal projects alike, with no account, no license key and no telemetry:

- **Step back debugging, on from the first session:** every program you debug records as it runs, so from any stop, an
  unhandled exception's included, you step back through the calls that led there with their values, and see which code
  ahead won't run.
- **A debugger with Hot Reload:** your edits put in the running program, the values methods returned, Smart Step Into,
  snapshot points that don't stop the program, decompiled libraries, and several programs debugged at once.
- **CPU and memory profiling:** call trees, flame graphs, and heap snapshots compared.
- **DB Deck, for your databases:** SQLite, PostgreSQL, SQL Server, MySQL, MongoDB, Redis, DynamoDB, Azure's and AWS's
  and more, browsed, queried with completion from the live schema, and edited in one transaction.
- **Designers and live trees:** a Windows Forms designer on Windows, drawn by Windows Forms itself, XAML previews for
  Avalonia, WPF and .NET MAUI as you type, the running app's Live Visual Tree, WinUI's too, and XAML Hot Reload.
- **Coverage and continuous testing:** the lines and branches a test run reached, marked in the gutter, and the tests
  your edit reaches rerun as you save.
- **An IDE your AI agent can drive:** Claude Code, Codex, GitHub Copilot, Antigravity or any MCP agent builds, tests,
  debugs and profiles through Passenger, and tries the app or game it builds.
- **Live requests with their SQL,** N+1s marked, and **EF Core migrations** with what would stop `dotnet ef` fixed
  first.
- **Debugging in containers and under Aspire:** every .NET service of a compose file, a Dockerfile or an AppHost
  debugged, reloaded and profiled where it runs, Aspire's metrics charted.
- **Blazor WebAssembly, debugged in the browser,** beside the server's code, Hot Reload keeping the page up.
- **Failed tests, pictured:** a failed Avalonia headless test (xUnit v3) carries a picture of each window as it was, in
  a Unit Tests window that runs xUnit, NUnit, MSTest an
