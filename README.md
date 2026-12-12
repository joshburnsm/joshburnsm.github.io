# joshburnsm.github.io

This GitHub Pages site contains three files that are required by
[`joshburnsm/pw-charge-by`](https://github.com/joshburnsm/pw-charge-by) for Tesla Fleet API authentication. Do not remove or rename them during site cleanup:

- `.nojekyll` prevents GitHub Pages from dropping the `.well-known` directory during Jekyll processing.
- `.well-known/appspecific/com.tesla.3p.public-key.pem` publishes the Tesla Fleet API application's public key. It must match the private key used by `pw-charge-by`; the private key does not belong in this repository.
- `callback/index.html` receives the Tesla OAuth redirect and displays the short-lived authorization code for the CLI flow.

The corresponding public URLs are:

- <https://joshburnsm.github.io/>
- <https://joshburnsm.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem>
- <https://joshburnsm.github.io/callback/>

## Rotate the Tesla key

1. Move `private-key.pem` and `public-key.pem` out of the `pw-charge-by` config directory as a backup, then run `pw-charge-by setup keygen`. If the old private key remains there, `keygen` deliberately leaves it alone and prints the old public key.
2. Copy the newly printed public key to `.well-known/appspecific/com.tesla.3p.public-key.pem` in this repository.
3. Merge the change and wait for the GitHub Pages deployment to finish. Pages is cached, so the old PEM may remain visible for a few minutes.
4. From the root of this repository, confirm that all three URLs above return HTTP 200 and that the served PEM matches the committed file:

   ```sh
   curl --fail --silent https://joshburnsm.github.io/ >/dev/null
   curl --fail --silent https://joshburnsm.github.io/callback/ >/dev/null
   curl --fail --silent \
     https://joshburnsm.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem \
     | diff - .well-known/appspecific/com.tesla.3p.public-key.pem
   ```

5. From `pw-charge-by`, run `pw-charge-by setup register` to register the new key with Tesla. Pages must publish the new key first: until then Tesla still has the old key for the domain. If the command reports a key mismatch, wait for Pages and its CDN to update, confirm the `diff` above again, and rerun it.
