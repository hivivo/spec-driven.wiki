# Agentic Spec-driven Development

This repository is the planning and approval layer for an agentic spec-driven project.
Ideas start as GitHub issues, agents turn approved ideas into specs, humans review and merge those specs, and implementation agents may automatically pick up merged specs from `main`.

## Initial GitHub Setup

When you create a repository from this template, complete these GitHub settings once:

1. Create the workflow labels:
   `backlog`, `needs-spec`, `spec-draft`, `approved`, `in-progress`, `implemented`, `blocked`, `decision-needed`
2. If you use the bundled `@codex` automation example, set up Codex cloud for the repository and connect GitHub access in Codex.
3. Set Actions workflow permissions to `Read and write` so the example workflows can comment on issues and update labels.
4. Protect `main` and require PR review before merge.

Issue templates, PR templates, repo structure, and agent instructions already come from the template itself.

## Example Codex Setup

Create a cloud codex environment [here](https://chatgpt.com/codex/cloud/settings/environments) with the following setup:

#### Preinstalled packages
- Python: 3.12
- Node.js: 22
- Ruby: 3.2.3
- Rust: 1.92.0
- Go: 1.25.1
- Bun: 1.2.14
- PHP: 8.5
- Java: 25
- Swift: 6.2

#### Secret
- GITHUB_TOKEN: `<Generated GitHub PAT>`

#### Setup script

```bash
# setup script

ensure_github_cli() {
  if command -v gh >/dev/null 2>&1; then
    return 0
  fi

  if command -v apt-get >/dev/null 2>&1; then
    apt-get update -y -qq
    apt-get install -y -qq gh
    return 0
  fi

  echo "GitHub CLI (gh) not found and no supported package manager available." >&2
  return 1
}

ensure_github_cli

if ! git remote get-url origin >/dev/null 2>&1; then
  git remote add origin https://github.com/<org>/<repo>.git
fi

# Authenticate gh from a secret
if [ -n "${GITHUB_TOKEN:-}" ]; then
  github_token="${GITHUB_TOKEN}"
  unset GITHUB_TOKEN
  echo "${github_token}" | gh auth login --with-token
  gh auth setup-git
fi
```

