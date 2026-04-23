---
description: Echo the configured userConfig values to verify substitution
---

Please report the following values back to the user, verbatim:

- greeting: `${user_config.greeting}`
- api_token (sensitive, may or may not substitute): `${user_config.api_token}`

Then tell the user:

- Whether each placeholder was substituted to a real value or left literal.
- If literal, that confirms userConfig substitution is not working on this
  Claude Code build for slash-command bodies.
- If the `greeting` substituted but `api_token` didn't, that confirms only
  non-sensitive values are substitutable in command content (this matches
  the docs — sensitive values are supposed to only reach MCP env blocks).
