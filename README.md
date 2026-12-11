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

1. Replace `.well-known/appspecific/com.tesla.3p.public-key.pem` with the public key that matches the new private key used by `pw-charge-by`.
2. Merge and deploy the Pages change.
3. From `pw-charge-by`, run `pw-charge-by setup register` to register the new key with Tesla.
4. Confirm that all three URLs above return HTTP 200 and that the served PEM matches the committed file:

   ```sh
   curl --fail --silent https://joshburnsm.github.io/ >/dev/null
   curl --fail --silent https://joshburnsm.github.io/callback/ >/dev/null
   curl --fail --silent \
     https://joshburnsm.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem \
     | diff - .well-known/appspecific/com.tesla.3p.public-key.pem
   ```
