# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/disease-monograph-app` on `master`, starting from
commit `dfcb5a300807420c1317b46690b1888bab415135` and tree `50ef728f42273f7195c226f6ddf87d8ea8cce296`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this SMART app fork. The frontend, bundled libraries, semantic-service boundary, FHIR mappings and clinical monograph content retain their existing behavior. The separately referenced semantic service is not fetched or invoked; no patient resource, endpoint, application runtime or clinical calculation is accessed or executed.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #5 (`781b51da3d66`). Neither new
path overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the two-file additive tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The two
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The current package manifest declares a FHIR client dependency and no npm build, test or serve scripts. The external semantic-service integration, browser and synthetic clinical-content checks were not run for this maintenance-only addition. The existing privacy workflow and applicable proposed-head requirements remain required.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [readme.txt](https://github.com/edithatogo/disease-monograph-app/blob/dfcb5a300807420c1317b46690b1888bab415135/readme.txt)
- [CONTRIBUTING.md](https://github.com/edithatogo/disease-monograph-app/blob/dfcb5a300807420c1317b46690b1888bab415135/CONTRIBUTING.md)
- [package.json](https://github.com/edithatogo/disease-monograph-app/blob/dfcb5a300807420c1317b46690b1888bab415135/package.json)
- [.github/pull_request_template.md](https://github.com/edithatogo/disease-monograph-app/blob/dfcb5a300807420c1317b46690b1888bab415135/.github/pull_request_template.md)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/disease-monograph-app/blob/dfcb5a300807420c1317b46690b1888bab415135/.github/workflows/privacy-secrets.yml)
