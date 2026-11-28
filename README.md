# Taxhance MCP

Plugins that let Claude work inside your tax software. This repository is the plugin marketplace for Claude Code: it lists the newest version of each plugin.

| Plugin | Tax software | Computer |
| --- | --- | --- |
| `drake-mcp` | Drake Tax | Windows |
| `proconnect-mcp` | ProConnect Tax | Windows |
| `proconnect-mcp-mac` | ProConnect Tax | Mac with Apple silicon (beta) |

## Install in Claude Code

Add the marketplace once:

```
/plugin marketplace add https://releases.taxhance.com/marketplace.json
```

Then install the plugin for your tax software:

```
/plugin install drake-mcp@taxhance
/plugin install proconnect-mcp@taxhance
```

On a Mac, install `proconnect-mcp-mac@taxhance` instead of `proconnect-mcp@taxhance`. Install one of the two, not both.

Install the plugin on the computer where your tax software runs. The first time you use it, it shows a code. Enter the code at https://mcp.taxhance.com/activate to link that computer to your Taxhance account.

## Get a new version

In Claude Code, open `/plugin`, go to Installed, select the plugin and choose Update now. Or run this in a terminal, with the name of the plugin you installed:

```
claude plugin update drake-mcp@taxhance
```

Then restart Claude Code, or run `/reload-plugins`.

To get new versions without asking, open `/plugin`, go to Marketplaces, select `taxhance` and turn on auto-update.

## Claude desktop app

If you use the Claude desktop app without Claude Code, download the plugin from https://mcp.taxhance.com and add it there.

## Help

https://mcp.taxhance.com
