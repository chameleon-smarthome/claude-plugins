# InHeat Control for Claude

InHeat Control lets property managers and building operators ask Claude about the buildings, apartments,
controllers, heating zones and meters they manage in InHeat Admin, in plain language. It is read-only: it cannot
change settings, restart controllers or control any device.

InHeat Control is offered to InHeat customers in the European Union and works with InHeat Admin accounts of EU projects.

## What you can ask

- Which controllers in my projects are offline right now?
- Give me a health overview of my project with its open issues.
- Which apartments have rooms that are not heating properly, and since when?
- How did the living room temperature change in flat 12 over the last two weeks?
- How much heat, cooling and water did an apartment use last month?

## How to use it

1. Install the plugin, then connect the InHeat Control connector (Customize, then Connectors).
2. Sign in with your InHeat Admin account. You only see the projects that account can open in InHeat Admin.
3. Ask a question in any language, or run the `/inheat-control:project-health` command for a weekly health report of
   one project.

## What data it accesses and sends

- The plugin talks only to the InHeat Control server at `https://ai.inheat.hu/mcp/inheat`, over HTTPS, after you sign in.
- Claude sends the server the tool calls it makes for your questions: their names and arguments (for example a
  project, a controller or a date range). Your conversation itself is not sent.
- The server returns data from your projects: buildings, apartments, controllers and their status, room
  temperatures and heating states, devices, issues and meter readings.
- Everything is read-only, and access is limited to the projects your InHeat Admin account can open.

## Support

Website: https://inheat.hu
Support: https://ai.inheat.hu/support
Privacy policy: https://ai.inheat.hu/legal/inheat-eu-claude-privacy-en.html
