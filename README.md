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

## Made for CodeCivitas

IslandScope writes its model for [CodeCivitas](https://github.com/gregordadera/CodeCivitas), which shows code as a city
you can walk through with your AI agent. CodeCivitas lists every analyzer it can show, with its languages and status:
[Where do the facts come from?](https://github.com/gregordadera/CodeCivitas#where-do-the-facts-come-from)

*Java is a registered trademark of Oracle and/or its affiliates. Kotlin is a trademark of the Kotlin Foundation.
IslandScope is not affiliated with either.*
