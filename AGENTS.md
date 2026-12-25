# Working on this project

This project is written in Nili, a small statically typed language. Run `nili docs` and read the guide before
writing any: Nili is not Rust, Go or Python, and code written from memory of those will not build.

- `nili check --json file.nili` gives every error with a help line. Check after each change.
- `nili run` runs the project, `nili build` builds it into build/. nili.toml says what it is called and lists its packages.
- `nili test` runs each `func test_name()`, `nili test name` only some. Add a
  test for each function that does real work: `assert(a == b)` shows both sides when it fails.
- `nili docs json` shows what std.json really has, and the same for every std module. `nili docs std` lists
  them. Don't call a function you have not seen there or in this project.
- `nili outline file.nili` lists a file's declarations, `nili info file.nili 12:5` the type of a name.
- `nili fmt file.nili` lays a file out the standard way.

The `nili` MCP server in .mcp.json has the same tools, and the hook in .claude/settings.json checks each .nili
file right after it is changed.
