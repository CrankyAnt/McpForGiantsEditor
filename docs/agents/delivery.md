# Delivery

A delivery is the implementation of one Work Brief or spec by `deliver-work` or `deliver-spec`, from its first commit until its work lands on the default branch. Long-running non-spec technical work runs under `orchestrator` and `playbooks` with its own agreed contract. All other work happens outside a delivery, such as `map-the-work`, `grill-and-document`, `triage-requests`, or an agent that uses `model-domain` on its own.

Every implementation Work Brief or spec, and no sliced ticket, records:

```markdown
## Delivery strategy

**Delivery path:** direct-main | dedicated-branch | none
**Publish boundary:** commit | commit-and-push | draft-pr | pr | merge | none
**Required validation:** <commands or policy>
**Reason:** <risk-based reason>
```

Use direct-main only for a recorded small, local, reversible change with no schema, data, dependency, security, authentication, public-API, or parallel-work risk, after relevant validation passes and when repository rules permit it. Small reversible documentation corrections may use direct-main after validation. The builder commits to the default branch and the user or delegating agent checks the result afterwards. Use `none` on both lines only for work whose only output is tracker content, such as comments or new issues; its builder changes no repository, stops after the published result and its independent receipt by a fresh subagent, and leaves closing the request to the user or delegating agent. Under dedicated-branch, the builder (or the delegating agent for `deliver-spec`) owns the branch and works up to the recorded boundary. Before deciding a PR's state, a fresh subagent receives the work under the receive contract and ticks only demonstrated criteria. Under `pr` the builder (or delegating agent for `deliver-spec`) opens a ready PR once every criterion is ticked and the user or delegating agent merges; under `merge` it merges after full receipt and the pre-merge gate. Missing evidence or an open decision keeps the PR draft.

Planning tickets inherit the invoking map's delivery strategy, or the repository strategy below when the map records no override. Apply an unambiguous direct-main exception autonomously; ask only when the applicable strategy genuinely cannot be determined.

Default to `merge`: the builder merges after independent receipt and the pre-merge gate. Choose `pr` only when the user or delegating agent must make the merge decision itself after complete evidence, and `draft-pr` for review before the evidence is complete. The boundary is chosen when the contract is written; a delegating agent follows it or changes the contract, never a prompt override. Builders never tick their own criteria and do not route findings. Missing acceptance evidence keeps the final PR draft.

## Repository strategy

**Delivery path:** dedicated-branch
**Publish boundary:** merge
**Required validation:** the relevant commands and workflows under `## Testing instructions` in `AGENTS.md`, scoped by `## Testing policy`
**Reason:** Repository changes require reviewable pull requests, independent receipt, acceptance evidence and passing CI before integration.

Changes follow `## Code style` in `AGENTS.md`.

## Gitleaks before a push

Before every `git push` that sends commits, Gitleaks must pass from the repository root. This covers a branch push, a forced push, a push of a ref other than `HEAD`, and a tag push. It does not cover operations on the provider, such as merging a pull request there or editing a file in its web interface, nor deleting a remote branch or tag.

First refresh the remote-tracking refs of the target remote. Then scan, for each pushed ref, the commits reachable from it that no remote-tracking ref of that remote contains; a push of several refs lists them all before `--not`:

```text
git fetch --prune <remote>
gitleaks git --log-opts="<ref> --not --remotes=<remote>" --redact --no-banner --no-color
```

Setup records the repository's Gitleaks options here; add them to the command: none. Agents scan with the Gitleaks version that the shared CI pins: `tools.gitleaks.version` in `actions/repository-hygiene/pins.json` of `CrankyAnt/SharedWorkflows` at `v1`, readable at `https://raw.githubusercontent.com/CrankyAnt/SharedWorkflows/v1/actions/repository-hygiene/pins.json`, as [The Gitleaks configuration and baseline](https://github.com/CrankyAnt/SharedWorkflows/blob/v1/actions/pipeline/consumer-kit/README.md#the-gitleaks-configuration-and-baseline) in the pipeline's consumer kit states. Before the scan, the agent reads that pin and compares it with the first line of the output of `gitleaks version`, any leading `v` removed. When Gitleaks is not installed, when the pin cannot be read, or when the installed version differs from the pin, the push waits and the agent reports it, naming the installed and the pinned version where known; the agent installs no Gitleaks itself. This gate applies to every push that sends commits, whatever route produced them, research branches included; local commits may precede it.
