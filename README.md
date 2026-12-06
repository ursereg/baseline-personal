# baseline layer: personal

A baseline layer: data only, no code that baseline runs. Check it with `baseline layer check`
(the pre-commit hook in this repo does the same), then list it as a layer in the machine's
baseline config. A layer's `ref:` there is a branch or tag, not a commit id.

## Layer hook files

A layer supplies content to core through these files, under its own `files/`. Core
deploys each one as a fragment named after the layer and removes it on the next `up` if
the layer stops applying to the host (only when baseline wrote it; a file with that name
that someone else made is left alone with a warning).

| layer file | deployed to | notes |
| --- | --- | --- |
| `files/shell/aliases.sh` | `~/.config/shell/aliases.d/<layer>.sh` | sourced by bash and zsh |
| `files/ssh/config.conf` | `~/.ssh/config.d/<layer>.conf` | mode 0600; `Include` comes before the core `Host *` defaults |
| `files/git/config` | `~/.config/git/layers/<layer>.gitconfig` | identity and other git settings |
| `files/git/gitdirs` | the git config's `[include]` and `[includeIf]` lines | one entry per line, `#` comments; `default` includes the layer's file unconditionally, any other entry is used verbatim as `gitdir:<pattern>` (end it with `/`, or git silently never matches) |
| `files/vscode/settings.json` | merged into `~/.config/Code/User/settings.json` | a JSON object; layers merge in order (objects deeply, lists concatenated), `vscode_settings_extra` last; baseline owns only the leaves and list items it sets |
| `files/vscode/extensions.txt` | installed with `code --install-extension` | `publisher.name@version`, one per line, `#` comments; any other line fails the run naming the layer and line |
| `files/vscode/vsix.yml` | `<data>/baseline/vscode-vsix/<name>-<version>.vsix`, then installed | a list of `{name: publisher.name, version, url, sha256}`; `name` and `version` must match the package's own ID and version; each file is fetched and sha256-verified on the controller, so it needs the network or a warm pin cache |
| `files/vscode/absent.txt` | uninstalled | extension IDs, one per line, `#` comments; removed whoever installed them, wherever the layer applies |
| `files/ca/*.pem` | the system trust store, or a user bundle | public certificates only (`-----BEGIN CERTIFICATE-----` blocks); a private key or any other content fails the run |

## gitdirs rules

`files/git/gitdirs` entries are used verbatim as `gitdir:<pattern>`:

- end every pattern with `/` (for example `~/git/` or `~/projects/customer/`), otherwise git
  never matches it;
- there is no `gitdir/i` (case-insensitive) special case: write the pattern as it is;
- no `"` in a pattern;
- `default` includes the layer's `files/git/config` unconditionally.

`baseline layer check` reports a pattern that breaks these rules.

Note: `baseline layer check` validates `files/ssh/config.conf` with `ssh -G`, which evaluates
`Match exec` lines (it runs their commands). Check only layers you trust.

## Git credentials on hosts

Prefer, in this order:

1. SSH agent forwarding, per host, in `files/ssh/config.conf`:

   ```
   Host gitea.example
       ForwardAgent yes
   ```

   Risk: root on the target can use your agent while you are connected. Mitigate with a
   dedicated key for git hosting and `ssh-add -c` (confirm every use).
2. HTTPS with the cache helper (the default on headless hosts).
3. A delivered token, opt-in: `git_credentials` (a list of `{url, username, secret}`, where
   `secret` is `{layer: <layer>, key: '<file stem>.<key path>'}`), allowed only when the host
   sets `git_credentials_allowed: true`. Use it only on machines where nobody else has root.

A layer may add its own credential helpers in `files/git/config`. baseline's delivered-token
stanzas are rendered last, so a layer's helper never receives the delivered token.

`git_url_shortcuts` (a layer var) is a list of source names from the machine's `sources.yml`,
for example `[gitea, github]`. Each host gets `git clone <name>:<repo>` shortcuts for the union
of the names its layers list; the prefixes come from `sources.yml` only. For hosts where only
port 443 is open, `ssh_git_over_443: [github, gitlab]` (any subset) sends git over SSH to those
providers on port 443, with their published host keys pinned.

Other layer vars: `vscode_settings_extra`, `vscode_install`, `edge_install`.

## Secrets

One age key per controller (the machine that runs baseline); a push target holds no keys.
`.sops.yaml` chooses recipients per file:

- `secrets/common.sops.yaml`: encrypted to every controller that uses this layer (the default
  file of `baseline secrets edit <layer>`);
- `secrets/<controller>.sops.yaml`: encrypted to that controller only.

Run `baseline init` on each controller to create its key and print the public key, then put
it in `.sops.yaml`. Read a value with
`lookup('mmacias.baseline.secret', '<file stem>.<key path>', layer='personal')`.
A `secrets/*.yaml` without a `sops:` key is plaintext and `baseline layer check` rejects it.

## Workflow

1. Edit the files above and `inventory/`.
2. `baseline layer check`
3. `pre-commit install` (gitleaks plus the check above), then commit.
4. `git remote add origin <url>` and push.
