# 2fifty provider template

Build your first [2fifty marketplace](https://2fifty.co/?marketplace) integration with a fictional two-step careers form. This example runs offline with synthetic data. No real employer is contacted.

## Start a provider

1. Choose **Use this template** to create your own public repository. Copying this template creates a new project. Forks are ineligible for submission.
2. Download and extract the [2fifty author kit](https://2fifty.co/assets/provider-kit.zip). Use Node.js 22. In the extracted `provider-kit` directory run `npm ci --ignore-scripts`.
3. Edit `provider.json` to define the exact host and job path, map visible controls and specify the expected receipt. Update `scenarios.json` with fictional observations. Do not include applicant details, real files, credentials or browser data.
4. Test from the author kit directory. Point `PROVIDER` at your project.

```sh
PROVIDER=../my-provider
node cli.mjs check "$PROVIDER"
node cli.mjs test "$PROVIDER"
node cli.mjs pack "$PROVIDER" ./release.json
```

The pack command prints the SHA-256 digest of the canonical definition. The output belongs outside the provider repository. Passing tests means the fictional observations matched your definition. A receipt candidate still needs independent verification before a live application could be confirmed.

## Submit a release

Sign in to [Publish a provider](https://app.2fifty.co/#publish). **Replace the content of `2fifty.txt` with your own public publisher proof.** Only use the proof explicitly labeled for this file. Never put an API key or password in this repository.

Commit your files, documentation and license, then push a Git tag matching the version in `provider.json`. For version `1.0.0`, use `v1.0.0`. Enter the repository URL, version, short description and provider fee in the portal. Submit for review. Fees are stated in USD per confirmed application. Sandbox tests are free and no payouts are enabled.

Every release is pinned to its own commit. For corrections, bump the version and push a new tag.
