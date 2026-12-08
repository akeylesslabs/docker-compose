# Modern PAM with an Akeyless Gateway

An example Docker Compose for evaluating Modern PAM on one host: the Akeyless Gateway, the Modern PAM
bastion (SSH, browser SSH, database and remote desktop sessions) and the remote desktop engine.
**Modern PAM is an internal release for testers.** This stack is for evaluation and small pilots, not production. For production use
the unified `akeyless-gateway` Helm chart with `modernPam.enabled: true`.

It is separate from the current bastion's files in the folder above. A gateway sends session setup to one bastion address per
route, so a gateway serves the current bastion or Modern PAM and not both. Do not point one gateway at both.

**Run every command in this guide from this `modern-pam/` folder** (`cd modern-pam`). `docker compose up` at the
repository root starts the current bastion's stack instead.

## Before you start

On your machine:

- Docker and Docker Compose v2.
- The Akeyless CLI, signed in to the same Akeyless account the gateway uses. A CLI profile for another account
  answers 401, even with `-g`.

On the Akeyless platform, create these first:

- **A signer key**: the RSA key the SSH certificate issuer signs with.
- **An SSH certificate issuer** signed by that key, with Secure Remote Access on. Set its host list (the targets users
  can pick), its SSH user, and its allowed users (below).
- **A gateway identity**: an access id and key the gateway signs in with.
- **A broker identity** for Modern PAM itself: its own API key auth method, not the gateway's, and a role on it that
  can read the issuer and every dynamic or rotated secret the bastion serves.
- **The user's role**: an SRA rule (Allow Access) on the issuer and the secrets, plus, on the Administrative Rules
  tab, Secure Remote Access set to `scoped` or `all`. Without that admin rule the Portal cannot list the bastion.

**The issuer's allowed users list `session_*` beside the target account**, for example `ubuntu,session_*`. The
bastion asks the issuer to sign a certificate for a per-session username of the form `session_<digits>`, and the
issuer refuses one that is not on its list (`the requested username session_... is not part of allowed user list`).
The target account stays on the list too, because with Secure Remote Access on, the platform derives the default
login from that list, and it cannot derive one from a pattern.

You also need:

- **The CA public key**, only for CLI connects: without `MODERN_PAM_SSH_CA_PUBLIC_KEY` the bastion serves no CLI
  connects (SSH, database and Kubernetes through `akeyless connect`), and every Portal browser session works. Set it to
  your gateway's SSH certificate issuer public key to turn CLI connects on. A later change removes the key entirely: the
  CLI will send its own key on connect. It is the public half of the signer key behind the issuer that clients pass with `-c`.
  `describe-item` on the issuer shows the signer key's name in `cert_issuer_signer_key_name`, and `get-rsa-public`
  on that key prints its SSH line:
  ```sh
  akeyless describe-item -n <ssh cert issuer>
  akeyless get-rsa-public -n <signer key> | awk -F'- SSH: ' '/- SSH:/{print $2}'
  ```
  The bastion accepts several CA keys, for several issuers: one key per line inside the quotes of
  `MODERN_PAM_SSH_CA_PUBLIC_KEY`, or in a file named by `MODERN_PAM_SSH_CA_PUBLIC_KEY_FILE`. For the file, leave
  `MODERN_PAM_SSH_CA_PUBLIC_KEY` empty (a non-empty value wins over the file) and enable the `ssh_ca.pub` mount in
  `docker-compose.yaml`.
- **The host key of every host on the issuer's host list**: `ssh-keyscan -p <port> <host>`.

## Prepare each SSH target

This step is only for CLI connects, which need the CA key above. Each SSH target's `sshd` must trust the issuer's signer
key, and the SSH user must exist there. On each target, as root:

1. Save the CA public key line from above as `/etc/ssh/akeyless_ca.pub`.
2. Add `TrustedUserCAKeys /etc/ssh/akeyless_ca.pub` to `/etc/ssh/sshd_config`.
3. Check the configuration and reload: `sshd -t && systemctl reload sshd` (the unit is `ssh` on Debian and Ubuntu).
4. Make sure the SSH user exists: `id <user>`.

Without this, the target refuses the login and the bastion reports `AKL-NET-001-13`, which looks like a bastion or
item fault.

## Set it up

1. Copy `gateway.env.example` to `gateway.env` and `modern-pam.env.example` to `modern-pam.env`. Edit both copies and replace every `XXXXXX`.
   The copies hold your keys and are ignored by git, so keep them out of source control.
   For the name in `MODERN_PAM_WEB_ALLOWED_ORIGINS`, see [Web portal](#web-portal).
   `ALLOWED_ACCESS_PERMISSIONS` in `gateway.env` lists the gateway's own access id, the Modern PAM (broker) access id
   and the access id of each person who manages the gateway, so that someone can manage it from the console.
   Put each id in its own entry with its own name. The gateway reads the list at start, so restart it after a change.
2. Create the bastion's host key, once. It must stay the same across restarts:
   `ssh-keygen -t rsa -b 2048 -m PEM -f ./hostkey -N '' -q && chmod 600 ./hostkey`
   - **Linux:** the bastion runs as user and group 65532, so hand the file to that user:
     `sudo chown 65532:65532 ./hostkey`. With rootless Docker, container user 65532 is a different host user: the
     host UID is the first number of your range in `/etc/subuid` plus 65531, so use that UID in the `chown`.
   - **Docker Desktop for Mac:** `chmod 600` is enough, and no `chown` is needed.

   The compose file mounts `./hostkey` from this folder, so keep this checkout where other users of the host cannot
   read it, such as under your home directory. If the bastion log says it cannot read the host key, check the file's
   owner and mode.
3. Create `./known_hosts` and put in it the host key of every host on the issuer's host list, because a host that is
   not listed is refused. For a port other than 22, the line starts with `[host]:port`, which `ssh-keyscan -p`
   writes for you. Every key type `ssh-keyscan` returns can stay.
   Before you add a key, compare its fingerprint (`ssh-keygen -lf <file>`) with one you got from a trusted source, such as the
   target's administrator or the host itself, because a scan can be intercepted and the bastion then trusts what you put here.
   Create the file before the first start (`touch ./known_hosts`), because Docker makes a directory of a missing mount source.
   The bastion reads the file only at start, so after a change run `docker compose restart akeyless-modern-pam`.
4. Start it. It runs the pinned `akeyless/modern-pam` 0.10.0 and `akeyless/gateway` 5.8.0 images:
   `docker compose up -d`
   To try another published `akeyless/modern-pam` tag, set it: `MODERN_PAM_VERSION=<tag> docker compose up -d`.

The bastion starts after the gateway's health check passes. The check proves that the gateway answers on 8000 and
reaches the Akeyless SaaS, not that the gateway signed in, so the bastion can still restart a few times until the
gateway accepts its sign-in. That is harmless.

## Check it

- Bastion: `docker logs akeyless-modern-pam` shows `preflight check ... GW-AUTH ... PASS` and `ssh gate listening`.
  GW-AUTH PASS is the proof that the gateway is up and signs the bastion in.
- Gateway: `curl http://localhost:8000/health` answers `Health Check Ok`. That alone shows only that the gateway
  reaches the Akeyless SaaS.

## Connect from the CLI

```sh
akeyless connect -c <ssh cert issuer> -t <user>@<target>:<port> -g http://<host>:8000 --via-sra <host>:2222
```

`-c` names the SSH certificate issuer, and every connect passes it. Add `-n <item>` only when a secret backs the
login, such as a database or remote desktop dynamic secret, or a rotated or static SSH password.

The gateway lists the bastion for the CLI to pick only on a gateway release that carries bastion registration
(5.8.0 and later), so on an older one name it with `--via-sra`.

`--ssh-extra-args` and `-C` take effect from Modern PAM 0.11.0, which applies them on the bastion. On 0.10.0, feed
commands on standard input instead: `printf 'id\nexit\n' | akeyless connect ...`.

## Web portal

Browser sessions go through the Zero Trust Portal that the gateway serves itself.

1. Pick a name for the gateway that is not `localhost`, and map it to `127.0.0.1` in `/etc/hosts`, for example
   `127.0.0.1 modern-pam.test`. On `localhost` the console's SAML sign-in never completes. That is a console and
   gateway bug, tracked in [ASM-22563](https://akeyless.atlassian.net/browse/ASM-22563).
2. On the SAML auth method you sign in with, add `http://<name>:8000/*` to the allowed redirect URIs.
3. In `modern-pam.env`, set `MODERN_PAM_WEB_ALLOWED_ORIGINS="http://<name>:8000"`: the full origin, with the scheme,
   as in the browser's address bar. Without the scheme SSH works, but the Portal's setup call compares the full
   origin, so remote desktop falls back to an older flow that never renders. Then recreate the bastion:
   `docker compose up -d --force-recreate akeyless-modern-pam`
4. Open `http://<name>:8000/sra/portal/`, sign in, pick the issuer and a host from its list, and launch.

Port 8888 is not published, and does not need to be: the gateway proxies `/sra/web-client/*` to the bastion through
`REMOTE_ACCESS_WEB_SERVICE_INTERNAL_URL` in `gateway.env`. The user's role also needs the Secure Remote Access admin
rule from [Before you start](#before-you-start), or the Portal cannot list the bastion.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The CLI says `Missing cert issuer name` | The issuer was passed with `-n` | Pass it with `-c`, see [Connect from the CLI](#connect-from-the-cli) |
| `the requested username session_... is not part of allowed user list` | The issuer's allowed users lack `session_*` | Add `session_*` beside the target account |
| The bastion reports `AKL-NET-001-13` | The target's `sshd` does not trust the signer key, or the user is missing | [Prepare each SSH target](#prepare-each-ssh-target) |
| A host you picked is refused | Its host key is not in `./known_hosts`, or the bastion has not restarted since you added it | Add it, then `docker compose restart akeyless-modern-pam` |
| The bastion log says `request Origin ... is not authorized` | `MODERN_PAM_WEB_ALLOWED_ORIGINS` lacks the origin the browser uses | Set it, see [Web portal](#web-portal) |
| The gateway loops on `Cannot fix permissions on /var/akeyless/conf/api-proxy` and turns unhealthy | Docker's disk is full | Free space (`docker system df` shows what uses it), or raise the disk limit in Docker Desktop's settings |
| After sleep or a network change, the bastion fails GW-AUTH with `503` `ACCESS_KEY-AUTH-CACHE`, and the gateway log says `Failed to fetch GW proxyJWT` | The gateway marked itself offline after a failed connectivity check, and stays offline after the network returns | `docker compose restart akeyless-gateway` |
| An image runs under emulation, for the wrong CPU architecture | A stale image with the same tag in Docker's local cache | `docker compose pull`, then `docker compose up -d` |

## Notes

- The first connection from a client asks about the bastion's host key. It does not change while `./hostkey` stays.
- `GATEWAY_VERSION` selects the gateway image tag, 5.8.0 by default. `MODERN_PAM_VERSION` selects the bastion image tag, 0.10.0 by default.
- Moving from the current bastion's stack: stop that stack first, because a gateway serves one bastion at a time.
