# Munch plugins

The [Munch plugin for Claude](plugins/munch/) connects your Munch workspace to Claude for company research, decision-maker searches and buying signals.

Read the [setup instructions, data disclosures and license](plugins/munch/README.md) before connecting.

## Install in Claude Code

This is a community marketplace maintained by Munch. Review the [plugin files](plugins/munch/) and run each command separately.

```text
/plugin marketplace add ethan-ab/munch-plugins
/plugin install munch@munch
/reload-plugins
```

Open `/mcp` to connect your Munch account. Check the workspace and permissions before approving. The plugin connects to the live Munch service. Searches can use paid credits. Never paste passwords or access tokens into chat.

To get updates, run `/plugin marketplace update munch`, then use `/plugin` to check for plugin updates. Installation does not imply endorsement by Anthropic.

For privacy requests or removal, email sales@use-munch.com. See [the data disclosures](plugins/munch/README.md#contact-sources-legal-basis-and-opt-out) before searching for people.
