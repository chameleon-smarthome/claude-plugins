# Chameleon Control for Claude

Chameleon Control lets property managers and building operators ask Claude about the buildings, apartments,
controllers, heating zones and meters they manage in Chameleon Admin, in plain language. It is read-only: it cannot
change settings, restart controllers or control any device.

Chameleon Control is offered to Chameleon customers in the European Union and works with Chameleon Admin accounts of EU projects.

## What you can ask

- Which controllers in my projects are offline right now?
- Give me a health overview of my project with its open issues.
- Which apartments have rooms that are not heating properly, and since when?
- How did the living room temperature change in flat 12 over the last two weeks?
- How much heat, cooling and water did an apartment use last month?

## How to use it

1. Install the plugin, then connect the Chameleon Control connector (Customize, then Connectors).
2. Sign in with your Chameleon Admin account. You only see the projects that account can open in Chameleon Admin.
3. Ask a question in any language, or run the `/chameleon-control:project-health` command for a weekly health report of
   one project.

## What data it accesses and sends

- The plugin talks only to the Chameleon Control server at `https://ai.chameleon-smarthome.com/mcp/chameleon`, over HTTPS, after you sign in.
- Claude sends the server the tool calls it makes for your questions: their names and arguments (for example a
  project, a controller or a date range). Your conversation itself is not sent.
- The server returns data from your projects: buildings, apartments, controllers and their status, room
  temperatures and heating states, devices, issues and meter readings.
- Everything is read-only, and access is limited to the projects your Chameleon Admin account can open.

## Support

Website: https://chameleon.sh
Support: https://ai.chameleon-smarthome.com/support
Privacy policy: https://ai.chameleon-smarthome.com/legal/chameleon-eu-claude-privacy-en.html
