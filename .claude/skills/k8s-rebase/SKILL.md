---
name: k8s-rebase
description: Rebase OVN-Kubernetes to a new Kubernetes version
argument-hint: "<version> (e.g., 1.36.0)"
user-invocable: true
allowed-tools: Bash, Read
---

# Kubernetes Rebase

Automates the k8s dependency rebase for OVN-Kubernetes. Phases 0-3
(mechanical) run via script. Phase 4 (build validation and fixups)
is agent-guided with antagonistic review.

**Usage:** `/k8s-rebase 1.36.0`

**Arguments:** $ARGUMENTS

---

## Phase 0-3: Mechanical Rebase

Run the orchestrator script. It handles prerequisites, dependency
derivation, codegen, and version reference updates.

```bash
#!/bin/bash
set -euo pipefail
REPO="$HOME/ovnk/ovn-org/ovn-kubernetes"
cd "$REPO" || { echo "ERROR: Cannot find repo at $REPO"; exit 1; }
exec ./go-controller/hack/k8s-rebase.sh $ARGUMENTS
```

If the script exits 0: already at target version, done.
If the script exits 1: error — diagnose from the output.
If the script exits 2: mechanical steps done, proceed to Phase 4.

---

## Phase 4: Build Validation and Fixups

### Step 1-2: Collect and categorize errors

Run the validation script to collect build/lint/test output and
categorize errors:

```bash
cd "$HOME/ovnk/ovn-org/ovn-kubernetes"
./go-controller/hack/k8s-rebase-validate.sh
```

If it exits 0, all validation passes — no fixups needed, done.
If it exits 1, read `/tmp/rebase-summary.txt` for categorized errors.

### Step 3: Fix errors

Read the error summary and the breakage patterns reference:

```bash
cat /tmp/rebase-summary.txt
cat "$HOME/ovnk/ovn-org/ovn-kubernetes/docs/k8s-rebase-patterns.md"
```

For each error category in the summary:

1. Read the extracted error lines (file paths and symbols)
2. Check if a pattern from the patterns file matches
3. Read the affected source files
4. Apply the fix — the minimal change that addresses the error
5. Commit with `--signoff` and a descriptive message
   (e.g., `"Fix e2e tests failure"`, `"Fix lint issues"`)

Each fix category gets its own independently revertable commit.

### Step 4: Re-validate

After each fix batch, re-run the validation script. Only proceed
to review once the failing step passes.

### Step 5: Antagonistic review

After each fix commit passes validation, run the review script:

```bash
COMMIT=$(git rev-parse HEAD)
./go-controller/hack/k8s-rebase-review.sh "$COMMIT" "ORIGINAL_ERROR_HERE"
```

If REJECT: revert the commit, retry with the review feedback.
Bound: if the same error has been fixed and reverted 2 times,
flag for human review instead of looping.

### Done

When all validation passes and all fixes are approved, the rebase
branch is ready for PR submission.
