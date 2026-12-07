# Security

## Reporting a vulnerability

Report suspected vulnerabilities privately through GitHub's "Report a vulnerability" button on this repository's Security tab. Do not open a public issue for a security problem. Expect an acknowledgment within seven days.

## Scope

In scope: the `eam` package (governor, `eam-proxy`, telemetry allowlist and pseudonymization, scorecard, org chart validator), the scripts in `scripts/`, and the CI workflow.

Out of scope: any agent runtime you run behind the proxy, and your model provider.

## Running `eam-proxy` safely

- The proxy speaks plain HTTP. Keep it on loopback, or put it behind a TLS-terminating reverse proxy on a private network. Bearer tokens sent over plain HTTP across a network can be read in transit.
- Without an `auth` section in the governor config the proxy refuses to listen beyond loopback. With one, every agent needs its own token, and a token works only on its own agent's path.
- Generate tokens as long random strings (32 bytes or more). The config stores only their SHA-256 hashes; keep the raw tokens in a private, git-ignored file.
- Keep the upstream API key in the `EAM_UPSTREAM_API_KEY` environment variable, never in the config file.
- Only an allowlist of request fields is forwarded upstream, and request bodies are size-limited.

## Known limitations

- The proxy has no rate limit of its own. Spend is bounded by the budget governor, not by request count.
- Upstream error messages are passed back to the calling agent, truncated to 500 characters.
- Pseudonymization uses a keyed hash. Anyone holding your salt can re-link pseudonyms, so keep the salt private and the same every month.
- The leak check in `scripts/boundary_check.py` uses patterns. It catches common identifiers and keys, not every possible leak. Review data before you publish it.
