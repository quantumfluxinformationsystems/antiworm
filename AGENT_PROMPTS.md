# Antiworm: prompts for your own agent

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)

You do not have to trust us. Each prompt below is written so that you can paste it into whatever agent you use (or follow it
by hand), and each check relies on tools we do not control. Do them in order: verify, scan, then install. If any check fails,
stop.

---

## 1. Verify what you downloaded

> I downloaded the Antiworm release into the folder `<FOLDER>`. Do the following and report every result word for word:
> 1. In that folder, run `sha256sum -c SHA256SUMS` (on macOS: `shasum -a 256 -c SHA256SUMS`). Every line must say OK.
> 2. Compute the hash of the `SHA256SUMS` file itself and compare it with the hash published in at least two independent
>    places listed in the README (for example the release page and an archive mirror). They must match.
> 3. If a signature file is present, verify it with `ssh-keygen -Y verify` against the public signing key, once published in the
>    README, using the namespace stated there. Report "Good signature" or the exact error.
> 4. Do not run, install or open anything from the folder yet.

## 2. Check it with outside tools

> Scan the verified Antiworm folder `<FOLDER>` with independent tools, without running any of its code:
> 1. Look up each file's SHA-256 on VirusTotal by hash first (do not upload files unless I say so).
> 2. Scan the folder locally with ClamAV (`clamscan -r <FOLDER>`).
> 3. Run static analysis: Semgrep (`semgrep scan --config auto <FOLDER>`) and, for Python files, Bandit (`bandit -r <FOLDER>`).
> 4. List every place the code could reach the network or start another program (search for sockets, HTTP clients,
>    `subprocess`, `exec`, `eval`, `os.system`). Report each with its file and line.
> 5. Check the dependencies with `osv-scanner` or `pip-audit` if a dependency file is present.
> Summarise what each tool found. Flag anything that opens a listening port, sends data out, or changes files outside its
> own folder.

## 3. Install it, contained

> Install Antiworm from the verified folder `<FOLDER>` only:
> 1. Never use `curl | sh`, and never install from any other copy.
> 2. Create a dedicated user or a virtual environment for it. Do not use administrator rights unless the README names the
>    exact step that needs them and why.
> 3. Run its own tests first, with the network off (for example `unshare -rn`, `firejail --net=none`, or a container with
>    `--network none`), and report the pass and fail counts.
> 4. While it runs, confirm that it opens no listening port (`ss -ltnup` on Linux, `lsof -iTCP -sTCP:LISTEN` on macOS).
> 5. Report what was installed and where.

## 4. Keep it from being reverted or swapped

> Protect my Antiworm installation at `<INSTALL_PATH>`:
> 1. Save a copy of `SHA256SUMS` somewhere offline (a USB drive or a printout).
> 2. Schedule a daily `sha256sum -c` of the installed files against that copy, and alert me on any change.
> 3. Turn off automatic updates. Install an update only after repeating steps 1 to 3 on the new release.
> 4. If the system supports it, make the installed files read-only to every account except an administrator, or immutable
>    (`chattr +i` on Linux).
> 5. Optionally add a file-integrity monitor (AIDE on Linux; on macOS, a scheduled hash check like step 2).

## 5. Keep your ideas from leaving your machine

> Help me limit what leaves my computer when I work with AI agents and tools:
> 1. Set up an outbound firewall that asks before any program connects out (OpenSnitch on Linux; LuLu or Little Snitch on
>    macOS). Allow only what I approve.
> 2. Run agents with the network off by default, and turn it on only for a named host when a task needs it.
> 3. Prefer local models for private work, and never paste keys, passwords or unpublished work into an online service.
> 4. Keep a log of which programs connected where (the firewall's log), and review it weekly.
> 5. Check each AI service's data settings (training use, retention) and choose the strictest settings available to me.

---

These prompts carry no internal names, keys, hosts or paths. Antiworm is licensed to anyone except corporations, under the
licence in `LICENSE.md`.
