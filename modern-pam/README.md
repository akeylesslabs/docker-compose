# Modern PAM with an Akeyless Gateway

An example Docker Compose for evaluating Modern PAM on one host: the Akeyless Gateway, the Modern PAM
bastion (SSH, browser SSH, database and remote desktop sessions) and the remote desktop engine.
**Modern PAM is an internal release for testers.** This stack is for evaluation and small pilots, not production. For production use
the unified `akeyless-gateway` Helm chart with `modernPam.enabled: true`.

It is separate from the current bastion's files in the folder above. A gateway sends session setup to one bastion address per
route, so a gateway serves the current bastion or Modern PAM and not both. Do not point one gateway at both.

## Before you start

- Docker and Docker Compose v2.
- A gateway identity: an access id and key the gateway signs in with, on an Akeyless account.
- A separate API key identity for Modern PAM itself (the broker), with permission to read the items it serves.
- The gateway's SSH certificate issuer public key, one line. With the Akeyless CLI:
  `akeyless get-rsa-public --name <your ssh cert issuer's key> | awk -F'- SSH: ' '/- SSH:/{print $2}'`
- The host key of each SSH target: `ssh-keyscan -p <port> <host>`.

## Set it up

1. Copy `gateway.env.example` to `gateway.env` and `modern-pam.env.example` to `modern-pam.env`. Edit both copies and replace every `XXXXXX`.
   The copies hold your keys and are ignored by git, so keep them out of source control.
   `ALLOWED_ACCESS_PERMISSIONS` in `gateway.env` (copied from `gateway.env.example`) has two entries: the gateway's own access id and the Modern PAM (broker) access id.
   Put each id in its own entry. The gateway reads the list at start, so restart it after a change.
2. Create the bastion's host key, once. It must stay the same across restarts. The bastion runs as user and group
   65532 and the file is readable only by its owner and by root on the host, and only through directories that
   allow it, so keep `./hostkey` in a directory only you can enter:
   `ssh-keygen -t rsa -b 2048 -m PEM -f ./hostkey -N '' -q && chmod 600 ./hostkey && sudo chown 65532:65532 ./hostkey`
   With rootless Docker, container user 65532 is a different host user: the host UID is the first number of your
   range in `/etc/subuid` plus 65531, so use that UID in the `chown`.
   If the bastion log says it cannot read the host key, check the file's owner.
3. Create `./known_hosts` and put your targets' host keys in it, one line each. A target that is not listed is refused.
   Before you add a key, compare its fingerprint (`ssh-keygen -lf <file>`) with one you got from a trusted source, such as the
   target's administrator or the host itself, because a scan can be intercepted and the bastion then trusts what you put here.
   Create the file before the first start (`touch ./known_hosts`), because Docker makes a directory of a missing mount source.
4. Start it. It runs the pinned `akeyless/modern-pam` 0.10.0 and `akeyless/gateway` 5.8.0 images:
   `docker compose up -d`
   To try another published `akeyless/modern-pam` tag, set it: `MODERN_PAM_VERSION=<tag> docker compose up -d`.

The bastion starts after the gateway reports healthy. If you start the services yourself in another order, the
bastion restarts until the gateway answers, which is harmless.

## Check it

- Gateway: `curl http://localhost:8000/health` answers `Health Check Ok`.
- Bastion: `docker logs akeyless-modern-pam` shows `preflight check ... GW-AUTH ... PASS` and `ssh gate listening`.
- Connect: `akeyless connect -n <item> -t <user>@<target>:<port> -g http://<host>:8000 --via-sra <host>:2222`.
  The gateway lists the bastion for the CLI to pick only on a gateway release that carries bastion registration
  (5.8.0 and later), so on an older one name it with `--via-sra`.

## Notes

- The first connection from a client asks about the bastion's host key. It does not change while `./hostkey` stays.
- `GATEWAY_VERSION` selects the gateway image tag, 5.8.0 by default. `MODERN_PAM_VERSION` selects the bastion image tag, 0.10.0 by default.
- Moving from the current bastion's stack: stop that stack first, because a gateway serves one bastion at a time.
