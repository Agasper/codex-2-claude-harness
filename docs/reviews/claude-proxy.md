# Claude Bridge 1.1.3 proxy review

Independent reviewer: Codex. The review covered the five-file change on top of
`a64d023` with SHA-256 `939ab014728dda46749861214f3a1ff57c77b030d4155454a4b7e24ea5632607`.
The original smoke suite and 21 offline tests passed.

## Findings and decisions

- **P2, Codex, accepted.** In `claudectl.py` lines 267–279, a saved profile path with
  missing settings silently inherited the caller's network environment. Reproduced
  with a temporary profile. Reject a stale saved path before starting Claude.
  Preserve the existing behavior for users with no saved path and no settings.
- **P2, Codex, accepted.** Lines 264–277 resolved a relative `CLAUDE_CONFIG_DIR`
  against the current directory. This could select a project's settings or switch
  profiles on resume. Require an absolute path after home expansion. Reject malformed
  multiline hints as well. Test both launch and resume with isolated profiles.
- **Privacy limitation, Codex.** The runner directs client output to run files.
  The review found no evidence that the actual client prints the proxy URL.
  Limit the change to keeping credentials out of runner arguments, metadata and
  diagnostics. Raw output from external programs remains sensitive.

## Verification

Both regression tests failed on the reviewed version and passed after the fixes.
All 23 offline tests and the CLI smoke suite passed. A stand-in executable verified
the exact environment in fresh Bash and Zsh login shells and via the installed
plugin. The run files contained no proxy URL. No model request was needed.
