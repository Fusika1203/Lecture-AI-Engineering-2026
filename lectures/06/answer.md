# Lecture 06 Answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1: `glossary_search_glossary`
  
  `--list-tools` showed only this one tool. It reaches the model in the same form as the tools of `app.agent` from Lecture 05 (`search_materials` and `make_quiz`): a name, the docstring as the description, and the arguments. The name now has the server name in front of it, and the argument schema has an extra `"title": "Query"`, which the directly registered tools do not have. Otherwise, I could not see a difference.

- STEP 2 [tool call]:
  
  ```text
  [tool call]   glossary_search_glossary({'query': 'homework'})
  ```
  
  I asked about the 3 homework levels with `gemini-3.5-flash-lite`. There was one tool call and 2 model responses, the same as in Lecture 03. The answer matched the glossary and ended with "Lecture 1".

- STEP 3 [tool call]:
  
  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```
  
  I asked for a three-line summary of the MCP website. The HTTP log shows that the fetch server first read `robots.txt` and then followed a redirect from the top page to the documentation intro page, which is the default behavior described in the exercise. The summary itself was fine.

- STEP 4 [tool call]:
  
  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
  ```
  
  After adding the AWS server, `--list-tools` showed 7 tools (glossary 1, fetch 1, AWS 5). I asked what S3 versioning is, and the top search result was the Amazon S3 FAQ. The answer was correct.

- **Observations and questions:**
  
  - The input grew with every server I added: about 790 tokens with the glossary only, about 2,100 with fetch, and about 6,300 with AWS, although each question used only one tool. All tool descriptions are sent with every request, so a server costs tokens even when its tools are not used.
  - The description of `fetch_fetch` is written as an instruction to the model: "Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access." I did not expect a tool description to talk to the model like this. It means the author of a server can change how the model behaves just through the description, so I would want to know who made a server before adding it.
  - The AWS tools already start with `aws___` on the server side, so with the `aws` prefix the name became `aws_aws___search_documentation`. It works, but it looks redundant.
  - The S3 answer still ended with "Lecture 1", which has nothing to do with AWS. The agent instructions say to end every answer with a lecture number, and the model followed this even here. With several servers, instructions written for the glossary also affect questions that use other tools.
  - **My question:** with 7 tools, the input was already about eight times larger than with one. Is there a common way to give the model only the tools it needs for a question, instead of all of them every time?

## Homework

<!-- Complete one of the Basic, Implementation, or Advanced levels. -->

- Level attempted: Advanced

- What you did:
  
  I compared how Claude Code configures MCP servers with our `app/mcp_servers.json`. I use Claude Code (version 2.1.197) in VS Code, so I read its official documentation on MCP:
  
  - https://code.claude.com/docs/en/mcp (checked on 2026-11-28)
  
  To check what the documentation says, I registered the two exercise servers in this repository at project scope:
  
  ```bash
  claude mcp add --scope project glossary -- uv run python -m app.mcp_server
  claude mcp add --scope project --transport http aws https://knowledge-mcp.global.api.aws
  ```
  
  Then I looked at the generated `.mcp.json` and the output of `claude mcp get`. I also tried to add the exercise entries without any changes with `claude mcp add-json`. At the end, I removed both servers with `claude mcp remove`, so nothing from this test is left in the repository.

- Results:
  
  | Research question            | Claude Code                                                                                                                                                         | `app/mcp_servers.json` (exercise)                                  |
  | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
  | Where the configuration goes | Added with `claude mcp add` (or `add-json`), or written by hand. Project scope goes to `.mcp.json` in the project root; local and user scope go to `~/.claude.json` | One fixed file, `app/mcp_servers.json`, read by `app/mcp_agent.py` |
  | Server started by a command  | `claude mcp add <name> -- <command> [args...]`, where everything after `--` is the server command. In JSON: `"type": "stdio"`, `command`, `args`, `env`             | `command`, `args`, and optional `env`                              |
  | Server connected by URL      | `claude mcp add --transport http <name> <url>`. In JSON: `"type": "http"`, `url`, and optional `headers`. SSE still works but is marked as deprecated               | Only `url`. The agent uses Streamable HTTP when `url` is there     |
  | Scope                        | local (the default: this project, only me), project (`.mcp.json`, shared through Git), and user (all my projects, only me)                                          | Only the agent in this repository                                  |
  
  The top-level key `mcpServers` and the stdio fields are the same, so the `glossary` entry was accepted as it was. The `aws` entry was not. `claude mcp add-json` rejected `{"url": "https://knowledge-mcp.global.api.aws"}` with "Invalid configuration", and the `.mcp.json` written by `claude mcp add` had `"type": "http"` for aws and `"type": "stdio"` for glossary. So Claude Code wants the transport written out, while our agent decides it only from whether `url` exists.
  
  Right after, I added them, `claude mcp get` showed both servers as "Pending approval". The documentation explains that Claude Code asks before it uses project-scoped servers from `.mcp.json`, because that file can come from someone else's repository. Our agent starts every server in the file without asking.
  
  Claude Code also has some features that the exercise file does not have:
  
  - environment variable expansion such as `${API_KEY}` (with a default value if needed), so tokens do not have to be written in a shared file
  - `headers` and OAuth login through `/mcp` for servers that need authentication
  - a rule for which definition wins when the same name is in several scopes (local first, then project, then user)
  
  The tool names are different too. In Claude Code, the glossary tool would be `mcp__glossary__search_glossary`, while in the exercise, it is `glossary_search_glossary`.

- **Observations and questions:**
  
  - The format is almost the same in both, so moving a server from the exercise to Claude Code was easy. The differences (`type`, scopes, approval) are mostly about safety and sharing with a team, which a small exercise agent does not need.
  - The approval step made me think again about STEP 3. If the fetch server were in a shared `.mcp.json`, everyone who clones the repository would run `uvx` on their own machine, so asking first seems reasonable to me.
  - Some parts of the documentation describe features for newer versions than the one I have, so this comparison is only valid for the date and version above.
  - **My question:** with only `url`, a client cannot tell Streamable HTTP from the older SSE transport. Is this the main reason Claude Code requires `type`, and will the field become unnecessary once SSE is removed?
