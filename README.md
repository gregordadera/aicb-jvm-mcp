# IslandScope for Java and Kotlin

**Code intelligence for Java and Kotlin over MCP.**

> **Status: in development.** There is no release yet, and nothing to install. Star or watch this repository to
> hear when the first version is out.

## What it is meant to become

IslandScope is being built as a local [MCP](https://modelcontextprotocol.io) server for Java and Kotlin projects, including
projects that mix both languages. It will read a project and let your AI agent ask what a text search cannot answer
reliably:

- where a class, interface or method is declared, and who uses it,
- how the code hangs together: inheritance, implemented interfaces, who calls whom, what a change would reach,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a Java or Kotlin backend can stand next to a TypeScript frontend in the same world.

## Safe with projects you do not trust

Reading a project must never run it. IslandScope will:

- never run Gradle or Maven, their build scripts or their plugins, and never run a test or the project itself;
- read build files as data only, never as code;
- read nothing outside the project and write nothing but the model you ask for.

## License

IslandScope will be free for individuals, education and smaller organizations. Larger organizations will need a
commercial license. The terms will be published here before the first release. Its source code is not public.

This repository holds the documentation and, later, the releases.

## Family

IslandScope belongs to a small family of code-model servers for CodeCivitas, all named *…Scope*. The others are free
and open source: [EcmaScope](https://github.com/gregordadera/EcmaScope) for TypeScript and JavaScript,
[SerpentScope](https://github.com/gregordadera/SerpentScope) for Python,
[GopherScope](https://github.com/gregordadera/GopherScope) for Go and
[ElephantScope](https://github.com/gregordadera/ElephantScope) for PHP.

*Java is a registered trademark of Oracle and/or its affiliates. Kotlin is a trademark of the Kotlin Foundation.
IslandScope is not affiliated with either.*
