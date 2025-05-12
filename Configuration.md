Minimum configuration
```
.
├── bash
│   ├── .bashrc
│   └── .dotatoignore
└── dotato.yaml
```

***


# `dotato.yaml`
Use `dotato init` to create example file.

```yaml
# dotato.yaml
version: v1

# Mode is either file or link.
mode: file

# Plans are used to select multiple groups. No other purposes.
#  - There is no reserved plan name.
#  - Empty plan means all groups.
plans:
  all:          # empty plan means all groups
  mypc: [bash]  # select groups with list

# Groups are used to group files and tag them with path.
#  - There is no reserved group name nor resolver name.
#  - You can use multiple resolvers in the same group.
#  - You can use tilde or env var in a resolver.
#  - '%FOO%' is not handled. Use '$FOO' or '${FOO}' instead.
#
# groups:
#   bash:
#     nux: "$HOME"
#     mac: "$MY_DIR/bash"
groups:
  bash:
    nux: "~"
    mac: "$HOME"

```

A directory containing `dotato.yaml` is recognized as a dotato directory.
- If `dotato.yaml` is not found in working directory, dotato will recursively move to parent directory to find `dotato.yaml` file.


***


# `.dotatoignore`
Rules in `.dotatoignore` file will be applied in dotato commands.
- Dotato decides which files to import/export with `.dotatoignore` file.
- Use ignore rule to exclude unnecessary files.

Currently dotato is depending on `github.com/sabhiram/go-gitignore` package to parse and apply ignore rules.

## Rule
dotato follows [gitignore](https://git-scm.com/docs/gitignore) rule.
- Rules can either include or ignore files/directories.
- Rules listed later in the ignore file take precedence.

Note that files in a ignored directory will always be ignored.

ex) You have:
```gitignore
# .dotatoignore
*
!themes/catppuccin.toml
```

Because you are ignoring all files and directories at line 1, dotato will not approach `themes` directory. So even though you included `themes/catppuccin.toml` at line 2, dotato will ignore it.





## Global rule
You can write global rule with a `.dotatoignore` file in the same directory with `dotato.yaml`
- It is treated as another group rule.
- It is applied first before each group rule.

### Usage: Ignore direct file
If you have a `README.md` in a group dir:
```
.
├── bash
│   ├── .bashrc
│   ├── .dotatoignore
│   └── README.md
├── .dotatoignore
└── dotato.yaml
```

Write global rule:
```gitignore
# .dotatoignore
README.md
```

Then dotato will ignore all the direct `README.md` file in each group directory.



### Usage: Ignore deep file
If you have many `README.md` in different depths:
```
.
├── bash
│   ├── deep
│   │   └── README.md
│   ├── .bashrc
│   ├── .dotatoignore
│   └── README.md
├── .dotatoignore
└── dotato.yaml
```

Write global rule:
```gitignore
# .dotatoignore
**/README.md
```

Then dotato will ignore all the `README.md` file in each group directory.



## Group rule
You can write group rule with `.dotatoignore` file in any depth under the group directory.
- Just like gitignore, each file will make effect at its place.
- If you don't write group rule, you are including everything.


