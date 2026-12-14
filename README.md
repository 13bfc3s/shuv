# Shuv

Shuv's site, docs and pricing live at **https://shuv.cloud**. The GitHub Pages site here (https://13bfc3s.github.io/shuv/) only forwards there, so there is one copy of the prices and product details.

## GitHub Action: approve from your phone

Holds a job until someone answers on their phone. The step passes only if the answer is one of `pass-on` (default: the first option).

```yaml
- uses: 13bfc3s/shuv@v1
  with:
    key: ${{ secrets.SHUV_KEY }}
    question: Deploy ${{ github.sha }} to production?
    timeout: 30m
    default: Reject        # nobody answers -> the step fails safely
- run: ./deploy.sh
```

Inputs: `key` (required, from a secret), `question` (required), `details`, `options` (default `Approve,Reject`), `pass-on`, `timeout` (default `30m`), `default`, `team` (ask everyone on your Shuv team), `escalate` (e.g. `5m`: ask the rest of the team if you haven't answered), `require-authentication`, `api`.
Outputs: `answer`, `answered-by`, `timed-out`, `verified-by`.

### Verified approvals (v1.1)

For production deploys, set `require-authentication: true`. The answer must then be confirmed with fingerprint, face or PIN in the
Shuv app, or a passkey or authenticator code in the browser. `verified-by` says how. The step fails if an answer comes back
unverified. A `default` recorded at the deadline is never verified, so it must be an answer that stops the job, like `Reject`; a default in `pass-on` is refused before anyone is asked.

```yaml
- uses: 13bfc3s/shuv@v1
  with:
    key: ${{ secrets.SHUV_KEY }}
    question: Deploy ${{ github.sha }} to production?
    require-authentication: true
    default: Reject
```

### Versions

Use `@v1`. It always points at the latest 1.x release, which today is `v1.1.0`. Pin `@v1.1.0` (or a commit SHA) if you want
an exact version. This repository is published from
[`integrations/github-action`](https://github.com/13bfc3s/notification/tree/main/integrations/github-action) in the Shuv repo.

Get an API key at https://shuv.cloud. Full docs: https://shuv.cloud/docs#integrations
