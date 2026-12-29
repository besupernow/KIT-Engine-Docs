# KIT Engine docs

The documentation site for **KIT Engine: Kittens Improved This Engine**, an independently maintained modified fork of Unreal Engine.

The site is built with [Mintlify](https://mintlify.com). Pages are MDX files, and `docs.json` holds the navigation and theme.

## Preview your changes

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000`.

Before you open a pull request, run:

```bash
mint validate
mint broken-links
```

## Where things are

| Folder | What's in it |
| :- | :- |
| `/` | Home, getting started, changelog and roadmap |
| `editor/` | The editor and launcher |
| `features/` | AngelScript, shading styles, style sheets and movement |
| `modding/` | Mod support, for developers and modders |
| `reference/` | UMG style sheet reference |
| `about/` | Why KIT exists, support and license |
| `images/` | Screens. These are design mockups until we have screenshots of KIT 27 |
| `snippets/` | Notes that appear on more than one page |

## Update the changelog

Add each change to the release in `changelog.mdx`, under **Added**, **Changed** or **Fixed**. Say what it means for the person using KIT, and link to the page that explains it.

When a feature's status changes, also update the table in `should-you-use-kit.mdx`.

`AGENTS.md` has the names and writing rules we follow.
