# Releasing

This fork publishes as `@lilohuang/zeroperl-ts`. The npm scope is independent
from the GitHub account, so the npm user must be named `lilohuang`, or an npm
organization named `lilohuang` must exist and grant the publisher access.

## First release

1. Verify the npm identity and enable 2FA:

   ```bash
   npm login
   npm whoami
   ```

2. From the exact commit to release, run all checks:

   ```bash
   npm ci
   npx --yes bun@1.3.14 test --timeout 30000
   npx --yes bun@1.3.14 run build
   npm pack --dry-run
   ```

3. Publish the first public scoped version:

   ```bash
   npm publish --access public
   ```

4. Configure token-free trusted publishing after the package exists:

   ```bash
   npm install --global npm@latest
   npm trust github @lilohuang/zeroperl-ts \
     --repo lilohuang/zeroperl-ts \
     --file publish.yml \
     --allow-publish
   ```

The trust command requires npm 11.15 or newer, write access to the package, and
2FA. The workflow uses a GitHub-hosted runner and grants only `contents: read`
and `id-token: write`.

## Later releases

Update the version and bundled WASM, run the checks above, merge the change,
then push the matching tag. The tag starts the trusted-publishing workflow.

```bash
npm version patch
git push origin main --follow-tags
```

Do not publish `@lilohuang/exiftool` until this runtime version is visible on
the public npm registry.
