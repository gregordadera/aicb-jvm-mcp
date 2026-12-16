# AIContextBuilder for Java and Kotlin (`aicb-jvm-mcp`)

**Semantic code intelligence for AI coding agents on Java and Kotlin.**
*Before AI changes your code, understand the impact.*

> **Status: in development.** There is no release yet, and nothing to install. Star or watch this repository to
> hear when the first version is out.

## What it is meant to become

AIContextBuilder for Java and Kotlin will give coding agents a compiler-accurate map of your Java and Kotlin projects,
including projects that mix both languages. It answers the questions an agent has to get right before it edits code:
who calls this, what a change reaches, which tests cover it, what dependency injection resolves, which code has side
effects. And it packs the code a task needs into compact, token-budgeted Markdown. It will run locally as an MCP
server and CLI for Claude Code, Codex, OpenCode, Cursor and any other MCP client that starts a stdio server; a desktop
app adds visual context selection, analysis and editing.

| | What your agent gets |
|---|---|
| **Code change intelligence** | The reach of a change before the edit: direct and transitive users, the tests that cover them, a risk level, and review evidence afterwards |
| **Semantic code intelligence** | Compiler-accurate symbol answers on large projects: overloads, interfaces, overrides, Java and Kotlin calling each other, and the dependency injection the code states |
| **Intelligent context engineering** | The code a task needs, within the budget the agent has, instead of a source dump |

It is the Java and Kotlin edition of AIContextBuilder (AICB). For C#/.NET, see
[`aicb-roslyn-mcp`](https://github.com/gregordadera/aicb-roslyn-mcp).

## See your project as a city: CodeCivitas

It will also write the whole project as one code model in the open `codecivitas.model/0.1` format.
[CodeCivitas](https://github.com/gregordadera/CodeCivitas) turns it into a city you can walk through with your agent,
and a Java or Kotlin backend can stand next to a TypeScript frontend in the same world.

## Safe with projects you do not trust

Reading a project must never run it. AIContextBuilder for Java and Kotlin will:

- never run Gradle or Maven, their build scripts or their plugins, and never run a test or the project itself;
- read build files as data only, never as code;
- read nothing outside the project and write nothing but what you ask for.

## License

It will be free for individuals, education and smaller organizations. Larger organizations will need a
commercial license. The terms will be published here before the first release. Its source code is not public.

This repository holds the documentation and, later, the releases.

*Java is a registered trademark of Oracle and/or its affiliates. Kotlin is a trademark of the Kotlin Foundation.
AIContextBuilder is not affiliated with either.*
