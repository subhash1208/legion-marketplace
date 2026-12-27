# Legion marketplace

The list of plugins Claude Code installs [Legion Solis](https://github.com/subhash1208/legion-solis) from. Only the list lives here; the
code, the documentation and the issues are in [`subhash1208/legion-solis`](https://github.com/subhash1208/legion-solis).

```
claude plugin marketplace add subhash1208/legion-marketplace#main
claude plugin install solis-full@legion
```

This needs Python 3.9 or newer, and Git on Windows. The one-command installer sets up more (safety rules, a security mode and the `solis`
command in your terminal): see the [install guide](https://github.com/subhash1208/legion-solis/blob/main/docs/install.md).

| Plugin | What it is |
| --- | --- |
| `solis` | Legion Solis |
| `solis-full` | Legion Solis with its three helper plugins, in one install |
| `ponytail`, `property-based-testing`, `mutation-testing` | The helper plugins, by other authors, each fixed to one reviewed version |
| `pstack` | An optional helper by another author, fixed to one reviewed version |
| `legion`, `legion-full` | The old names. They are empty and only bring the new ones |

`.claude-plugin/marketplace.json` is written by `tools/product_list.py` in the code repository. Please open issues and pull requests there.

License: [Apache-2.0](LICENSE). Each helper plugin keeps its own author's license.
