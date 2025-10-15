# Creating a CTF Challenge for **pwncore**

A short, focused guide that explains how to make a challenge image compatible with the **pwncore** dynamic-flag backend.

---

## Required files & layout (inside the challenge image)

Place these files in your Docker image (e.g. in the image build context):

```
/ (root of image)
├─ gen_flag         # executable script (required)
├─ challenge.bin    # example binary or compiled challenge (optional)
└─ assets/          # optional static assets (images, helper files)
```

**`/gen_flag`** must be executable and behave as follows:

* Accept the generated flag as the **first CLI argument** (i.e. `$1`).
* Produce any per-user files inside the container.

Example `gen_flag` invocation (how pwncore runs it):

```
/gen_flag c0d{example_generated_flag}
```

---

## Minimal `gen_flag` example (shell)

````sh
#!/bin/sh
FLAG="$1"
# ... use the flag and generate files required for your CTF
````


---

## Vague architecture flow (mermaid)

Below is a high-level diagram showing pwncore’s components and how a challenge instance is created.

```mermaid
flowchart TD
  Player["Player (Browser)"] -->|click Start| WebFrontend["Web Frontend"]
  WebFrontend -->|request| PwncoreBroker["pwncore"]
  PwncoreBroker -->|create container| DockerDaemon["Docker API / Host"]
  DockerDaemon --> Container["Challenge Container (ephemeral)"]
  Container -->|exec| GenFlag["/gen_flag <FLAG>"]
  Container -->|serve| ChallengeService["Challenge (TCP/HTTP/etc)"]
  Player -->|connect to| ChallengeService
  PwncoreBroker -->|cleanup| DockerDaemon
````

---

## Quick checklist for packagers

* Include an executable `/gen_flag` that accepts the flag as `$1`.
* Ensure `/gen_flag` writes all generated assets to `/dist` directory.
* Avoid writing flags to logs. Keep any flag files permissions-restricted (e.g. `0600`).
* If your challenge needs network access or ports, document which ports your image uses (include `EXPOSE` in your Dockerfile).
* Test by running the image locally and invoking `/gen_flag <FLAG>` to ensure it produces the expected files.

---

## Example README snippet (what players see)

```
# my-pwn-challenge

Connect to the service on the provided host:port and find the flag in the process memory or configuration. Example: `nc <host> <port>`.
```

---
