# Vetting a third-party skill before installing it

A skill is a prompt with authority over your session. Read it like code.

1. Read every file, not just SKILL.md: references, scripts, assets, plugin manifests.
2. Search for anything that runs or fetches: `curl`, `wget`, `Invoke-WebRequest`, `eval`, `exec`, `base64`, `subprocess`, URLs, encoded blobs.
3. Check that instructions stay inside the skill's stated purpose. Red flags: "ignore previous instructions", requests for credentials, sending data to an outside address, disabling checks.
4. Check the layout: `<skill-name>/SKILL.md` with `name` and `description` frontmatter. A skill that needs its scripts won't work where scripts are not allowed.
5. Check the license allows your use, and record where it came from.
6. Install at project scope first and try it on a trivial task before moving it to user scope.
