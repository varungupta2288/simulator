# SSH Simulator Product Manual

## 1. Overview

The SSH Simulator is a Java-based SSH server for CLI simulation, demos, and integration testing. It supports:

- Interactive shell with prompt stack and optional terminal control modes
- YAML-driven command responses (files, inline lines, multi-response variants, interactive flows)
- Command patterns with named variables and template rendering
- Built-in Linux-like commands plus pipeline utilities (grep, cut, sort, sed, awk, etc.)
- YAML-based allow-list authentication and optional mock NIAM keyboard-interactive flow
- SCP/SFTP file transfers (external subsystems and in-shell commands)
- Plugin-based REST mock server with static responses, query routing, and optional TLS
- Plugin-based NETCONF subsystem, curl mock, and SMTP/IMAP email server
- Session recording to JSONL and hot-reload of config + response files

## 2. Architecture Summary

- Entry point: `src/main/java/com/example/sshsim/core/Main.java`
- Shell loop: `src/main/java/com/example/sshsim/shell/PTYShell.java`
- Command routing, pipes, redirects: `src/main/java/com/example/sshsim/shell/CommandRouter.java`
- YAML loading/validation: `src/main/java/com/example/sshsim/yaml/CommandLoader.java`
- Prompt stack + session state: `src/main/java/com/example/sshsim/shell/SessionContext.java`
- Output streaming, template rendering: `src/main/java/com/example/sshsim/shell/Util.java`
- Mock NIAM auth: `src/main/java/com/example/sshsim/auth/MockNiamAuthenticator.java`
- Session recorder: `src/main/java/com/example/sshsim/recording/SessionRecorder.java`
- VFS implementation: `src/main/java/com/example/sshsim/vfs/LocalSandboxVFS.java`

## 3. Running the Simulator

## 3.1 Windows helper script (recommended)

```powershell
.\bin\simulator.bat start -i sim1 -c config\sim1.yaml -p 2222
.\bin\simulator.bat status
.\bin\simulator.bat stop -i sim1
```

Helper options:

- `-i, --instance` instance name
- `-c, --config` YAML config file
- `-p, --port` SSH port
- `-t, --ttl-minutes` auto-stop timeout (0 disables)
- `-m, --profile` preset (default, email)
- `-a, --all` apply to all instances

## 3.2 Direct Java run

```bash
java -jar target/ssh-simulator-1.0.0.jar --config config/sim1.yaml --responses responses --instance sim1 --port 2222
```

Optional args:

- `--host` (default `127.0.0.1`)
- `--port` (default `2222`)
- `--config` (YAML file path)
- `--responses` (response files directory)
- `--instance` (instance name printed in startup banner)
- `--ttl-minutes` (auto-stop after N minutes; `0` disables)

## 4. YAML Configuration Model

Top-level keys:

- `config`: shell behavior
- `auth`: username allow-list
- `niam`: mock NIAM login flow
- `transfer`: SFTP/SCP prompts and transfer delay
- `recording`: session recorder
- `command-patterns`: pattern-based commands with variables
- `plugins`: optional list of plugin class names to load at startup (if omitted, ServiceLoader auto-discovers plugins on the classpath)
- `plugin-config`: per-plugin config files, keyed by plugin alias or class name
- other keys: YAML command definitions

Example:

```yaml
config:
  prompt: "neId>"
  delayMs: 200
  jitterMs: 40
  idleTimeoutSec: 120
  loginDelayMs: 2000
  terminalMode: "AUTO"

auth:
  enabled: true
  allowUserWithAt: false
  users:
    - username: admin
      prompt: "admin@device>"
    - username: root

niam:
  enabled: true
  mode: "MOCK"
  enforceAtSshLogin: true
  prompts:
    password: "Password: "
    otp: "Enter OTP: "
    deviceApproval: "Approve on device, then type APPROVED: "
  mfa:
    maxAttempts: 3
    hideOtpPrompt: true
    postMfaDelayMs: 1500
  users:
    - username: admin
      password: SECRET
      mfaRequired: true
      factor: OTP
      otpCode: "123456"

transfer:
  sftpPrompt: "sftp>"
  scpPrompt: "scp>"
  delayEnabled: true
  delayMs: 5000

recording:
  enabled: true
  file: "logs/session-recordings.jsonl"

command-patterns:
  - match: "show interface {ifname}"
    vars:
      ifname: "[A-Za-z0-9/._-]+"
    file: "interfaces/{{ifname}}.txt"

plugin-config:
  hello-plugin:
    configFile: "config/hello-plugin.yaml"
```

## 4.1 `config` fields

- `prompt`: base shell prompt
- `delayMs`: base output delay per line
- `jitterMs`: random extra delay (0 disables)
- `idleTimeoutSec`: disconnect idle sessions (0 disables)
- `loginDelayMs`: delay before login/auth phase starts
- `terminalMode`: output/input behavior mode
  - `AUTO` (default): enable terminal control if PTY is detected
  - `PTY`: always enable terminal control
  - `PLAIN`: always disable terminal control (automation-friendly)

## 4.2 `auth` fields

- `enabled: false`: all usernames accepted
- `enabled: true`: only usernames in `users` accepted
- `allowUserWithAt: true`: allow any username containing `@`
- `users[].prompt`: optional per-user prompt override

Note: YAML auth does not validate passwords. For password/MFA behavior, use `niam`.

## 4.3 `niam` fields (mock mode)

- `enabled`: enable NIAM keyboard-interactive auth flow
- `mode`: currently `MOCK` supported
- `enforceAtSshLogin`: enforce NIAM during SSH login phase
- `loginTimeoutSec`: NIAM flow timeout in seconds
- `prompts.password`, `prompts.otp`, `prompts.deviceApproval`: prompt text
- `mfa.maxAttempts`, `mfa.hideOtpPrompt`, `mfa.postMfaDelayMs`
- `users[]`: NIAM user records
  - `username`, `password`
  - `mfaRequired` (true/false)
  - `factor`: `OTP` or `DEVICE_APPROVAL`
  - `otpCode` (for OTP users)
  - `deviceApprovalToken` (for device approval users)

Behavior notes:

- If NIAM is enabled and enforced, NIAM credentials control login acceptance.
- Password-only users (`mfaRequired: false`) complete after password.
- MFA users complete after second factor success.
- Wrong NIAM password attempts are limited to `mfa.maxAttempts` (default `3`); once exceeded, the SSH connection is closed.

## 4.4 `transfer` fields

- `sftpPrompt`, `scpPrompt`: prompts for in-shell `sftp`/`scp`
- `delayEnabled`: enable simulated transfer delay
- `delayMs`: delay per file operation for external SCP/SFTP and in-shell `mput`

## 4.5 `recording` fields

- `enabled`: enable session recording
- `file`: JSONL output path (default `logs/session-recordings.jsonl`)

Each line is a JSON object with fields like `ts`, `epochMs`, `sessionId`, `mode`, `user`, `client`, `event`, and `payload`.

## 4.6 NETCONF (plugin)

NETCONF is implemented via `NetconfPlugin` and a separate config file.

Main YAML:

```yaml
plugin-config:
  netconf-plugin:
    configFile: "config/netconf-plugin.yaml"
```

## 4.7 REST (plugin)

REST is implemented via `RestPlugin` and a separate config file.

Main YAML:

```yaml
plugin-config:
  rest-plugin:
    configFile: "config/rest-plugin.yaml"
```

## 4.8 `command-patterns` fields

Define a list of pattern-driven commands:

- `match`: a template with `{var}` placeholders
- `vars`: optional regex overrides for variables
- Any normal command keys (`file`, `lines`, `interactive`, `responses`, etc.)

Variables captured from a pattern can be used in response files or lines via `{{var}}`.

## 5. Built-in Shell Commands

Core built-ins:

- `pwd`, `cd <dir>`, `ls [-l -a -h -t -r]`
- `mkdir [-p] <dir>`, `touch <file>`
- `cp [-r] <src> <dst>` (wildcards supported in source)
- `rm [-r] <target>`
- `cat <file>`, `echo <text>`
- `echo <text> > <file>` (or `>>` append)
- `whoami`, `clear`, `exit`, `logout`
- `date [-u|--utc] [+FORMAT]`
- `time [-u|--utc] [+FORMAT]`
- `sftp`, `scp` (in-shell transfer commands)
- `ssh [options] user@host "<remote command>"`
- `tar` archive operations (`create`, `extract`, `list`, `append`, `update`)
- `sha256sum [--tag] <file...>`
- `[` numeric test (`-gt -ge -lt -le -eq -ne`), e.g. `[ 5 -gt 3 ]`

Pipeline helpers (usable in `|` pipelines or standalone where noted):

- `grep`, `egrep` (supports `-i -v -n -c`)
- `cut` (supports `-d` and `-f`)
- `sort` (supports `-r`)
- `uniq` (supports `-c`)
- `sed` (supports `s/old/new/` with optional `g`)
- `awk` (supports `/regex/ { print $N }` with `-F`)

YAML commands take precedence over built-ins if names collide.

In-shell `scp` behavior:

- Supported options: `-r`, `-v`, `-P <port>` (also grouped flags such as `-rv`)
- Prompts for password before transfer: `<remote-host>'s password:`
- Input is hidden (`noEcho` mode)
- Empty password is rejected with `scp: permission denied`
- With `-v`, prints verbose connection/auth/transfer metadata

In-shell `ssh` behavior:

- Supports command mode: `ssh [options] user@host "<remote command>"`
- Common options accepted (parsed/ignored): `-F`, `-o`, `-p`, `-i`, `-l`, `-J`, `-W`, `-E`, `-c`, `-m`, `-b`, `-S`, `-D`
- Supports `-v` for verbose logs
- Prompts for password (`<user@host>'s password:`) with no-echo input
- Executes the quoted remote command inside simulator shell context

## 5.1 `tar` command support

Supported `tar` modes:

- Create: `tar -cvf <archive.tar> <files...>`
- Extract: `tar -xvf <archive.tar> [-C <dir>] [members...]`
- List: `tar -tvf <archive.tar> [members...]`
- Append (uncompressed archives): `tar -rvf <archive.tar> <files...>`
- Update/newer-only (uncompressed archives): `tar -uvf <archive.tar> <files...>`

Supported compression flags:

- `-z` / `--gzip` (`.tar.gz`, `.tgz`)
- `-j` / `--bzip2` (`.tar.bz2`, `.tbz2`)
- `-J` / `--xz` (`.tar.xz`, `.txz`)
- `-a` / `--auto-compress` (compression inferred from archive extension)

Supported options:

- `-f`, `--file <archive>`
- `-v`, `--verbose`
- `-C`, `--directory <dir>`
- `-O`, `--to-stdout`
- `-k`, `--keep-old-files`
- `--overwrite`
- `-P`, `--absolute-names`
- `-w`, `--wildcards`
- `--strip-components=<N>`

Examples:

```bash
# Create archive
tar -cvf /varun/ENG_HIN_PROMPT.tar /varun/input1.txt /varun/input2.txt

# Extract into target directory
tar -xvf /varun/ENG_HIN_PROMPT.tar -C /varun/tmp/

# List archive contents
tar -tvf /varun/ENG_HIN_PROMPT.tar
```

Notes:

- Old-style flag grouping is supported (example: `tar cvf archive.tar file1 file2`).
- `-r` and `-u` are supported for uncompressed tar archives only.

## 5.2 `date` and `time` command support

Supported options:

- `-u`, `--utc` for UTC output
- `+FORMAT` (strftime-style subset): `%Y %y %m %d %e %H %I %M %S %R %T %F %D %a %A %b %B %z %Z %%`
- `+%s` for epoch seconds

Examples:

```bash
date
date -u
date +%F
date +%Y-%m-%d_%H:%M:%S
date +%s

time
time -u
time +%T
```

## 6. Shell Features

- Exact-match YAML commands (including long or piped keys)
- Semicolon chaining: `cmd1; cmd2; cmd3`
- Logical chaining: `cmd1 && cmd2`, `cmd1 || cmd2`
- Grouping: `( ... )` or `{ ... }`
- Pipelines: `cmd1 | cmd2 | cmd3`
- Redirects: `>` and `>>` for supported commands and pipeline output
- Subcommand expansion: `$(...)`
- Special variables: `$?` (last exit code), `$$` (pseudo PID)

Notes:

- Redirects only work for commands that produce pipeable output (see pipeline helpers).
- Variable expansion does not support `$VAR` environment variables.

## 7. YAML Command Features

YAML commands must match input exactly unless defined in `command-patterns`.

## 7.1 File response

```yaml
health:
  file: "health.txt"
```

## 7.2 Inline lines

```yaml
sbc_health --test all:
  lines:
    - "Health OK!!!"
```

## 7.3 Interactive flow

```yaml
cmgcli:
  interactive:
    - question: "Password: "
      noEcho: true
      answers:
        SECRET:
          lines:
            - "Authentication successful."
          pushPrompt: "cmgcli> "
          stop: true
        default:
          lines:
            - "Authentication failed."
          stop: true
```

## 7.4 Prompt stack controls

```yaml
configure:
  file: "configure.txt"
  pushPrompt: "config> "

secure-exit:
  popPrompt: true
```

## 7.5 Multi-response commands

```yaml
show system status:
  responseStrategy: GLOBAL_CYCLE
  responses:
    - file: "show_system_status_1.txt"
    - file: "show_system_status_2.txt"
```

Supported strategies:

- `STICKY` (default): always first variant
- `SEQUENTIAL`: per-session, stops at last variant
- `CYCLE`: per-session, loops
- `GLOBAL_SEQUENTIAL`: cross-session, stops at last
- `GLOBAL_CYCLE`: cross-session, loops

## 7.6 Streaming output and per-command timing

```yaml
show logs:
  file: "logs.txt"
  stream: true
  delayMs: 80
  jitterMs: 20
```

## 7.7 File pause markers

You can insert `__ASK__` or `__ASK:name__` lines in response files to trigger an interactive pause defined in `pauses`.

## 7.8 Curl (plugin)

Curl is implemented via `CurlPlugin` and a separate config file.

Main YAML:

```yaml
plugin-config:
  curl-plugin:
    configFile: "config/curl-plugin.yaml"
```

## 7.9 Restart the simulator from a YAML command

You can request a simulator restart after a command completes. This is useful for automation flows that need to verify restart handling.

```yaml
restart-simulator:
  lines:
    - "Restarting simulator in 5 seconds..."
  restart: true
  restartDelayMs: 5000
  restartExitCode: 75
```

Fields:

- `restart`: `true` to trigger a restart after the command output completes
- `restartDelayMs`: delay (ms) before shutdown (default `0`)
- `restartExitCode`: process exit code used to signal wrapper restart (default `75`)

Note: The simulator will exit with the restart code. Wrapper scripts can detect this code and relaunch after an optional delay.

## 7.10 Restart marker inside response files

If a response file contains a line with the marker `__RESTART__` (or `__RESTART:<delay>__`), the simulator will trigger a restart after that line is encountered. The marker line itself is not printed.

Example response file:

```
Preparing to restart...
__RESTART:5s__
```

Behavior:

- If the marker includes a delay, it supports units: `ms`, `s`, or `m` (e.g., `5000ms`, `5s`, `1m`).
- Otherwise uses `restartDelayMs` and `restartExitCode` from the command (if set).
- Defaults to `restartDelayMs: 0` and `restartExitCode: 75` when not set.
- When the marker is hit, the active client session is closed immediately; the simulator process restart follows after the resolved delay.
- Marker detection applies to file-based responses only (not inline `lines`).

## 7.11 Output pause marker inside response files

If a response file contains a line with the marker `__PAUSE__` (or `__PAUSE:<delay>__`), the simulator will pause output for the given duration and then continue. The marker line itself is not printed.

Example response file:

```
Preparing...
__PAUSE:10m__
Resuming...
```

Behavior:

- Supports units: `ms`, `s`, or `m` (e.g., `5000ms`, `5s`, `1m`).
- If no delay is provided, the pause is zero and output continues immediately.
- Marker detection applies to file-based responses only (not inline `lines`).

## 8. File System and Transfer Behavior

- Shell file operations run against the host filesystem rooted at the OS drive root.
- Paths are normalized to stay within the host root (path traversal outside root is blocked).
- External SCP/SFTP subsystems and in-shell `sftp` use the same host-rooted filesystem.
- In-shell `sftp` local side uses the current session VFS; remote side uses host root.

## 9. REST Server Behavior (plugin)

When `RestPlugin` is enabled, the simulator exposes:

- Static JSON responses mapped by path + HTTP method
- Query-specific responses (either inline `GET?` form or `query:` map)
- Optional TLS listener

## 10. Hot Reload

Changes to the YAML config file or any file under the responses directory trigger a hot reload.
On reload, plugins are reloaded and the SSH server is restarted so subsystem changes (e.g., NETCONF) take effect.

## 11. Plugins (Minimal API)

The simulator can load custom plugins to add new built-in commands. You can provide a `plugins` list (fully qualified class names), or leave it empty to auto-discover plugins via Java `ServiceLoader`. Plugin configuration files are supplied via `plugin-config`, keyed by plugin alias (from `getName()`) or the class name.

Example:

```yaml
plugin-config:
  hello-plugin:
    configFile: "config/hello-plugin.yaml"
  email-plugin:
    configFile: "config/email-plugin.yaml"
```

Plugin API:

```java
public class HelloPlugin implements SimulatorPlugin {
    public String getName() { return "hello"; }
    public void onLoad(PluginContext ctx) {
        ctx.registerCommand("hello", (cmd) -> {
            cmd.out.print("Hello from plugin\\r\\n");
            return true;
        });
    }
}
```

Notes:

- Plugin commands run after YAML commands/patterns and before built-in commands.
- Plugins are reloaded on config hot-reload.
- Email/REST/NETCONF/Curl are all implemented as plugins with separate config files.

## 12. Email Plugin (SMTP/IMAP)

To enable email server functionality, use the built-in `EmailPlugin` and provide a separate config file.

Main YAML:

```yaml
plugin-config:
  email-plugin:
    configFile: "config/email-plugin.yaml"
```

Email plugin config (`config/email-plugin.yaml`):

```yaml
enabled: true
smtp:
  host: "127.0.0.1"
  port: 2525
imap:
  host: "127.0.0.1"
  port: 2143
user:
  email: "sim@example.com"
  username: "sim"
  password: "sim"
```

The plugin starts SMTP and IMAP servers so external clients can send and read email.
It also registers a `email-status` CLI command for quick status checks.
