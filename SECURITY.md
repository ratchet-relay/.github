# Security policy

This policy covers every repository of the Ratchet Relay organization: the server, the client
SDKs, the web console and the deployment modules.

## Report a vulnerability

Please do not report a security problem in a public issue, discussion or pull request.

Report it privately, in either of these ways:

- On GitHub: open the **Security** tab of the affected repository and choose **Report a
  vulnerability**. This is the preferred way: the report, the fix and the advisory stay together.
- By email: security@ratchetrelay.com.

Please include:

- the repository and the version (for the server, the output of `rrd --version`) or commit;
- what an attacker can do, and what they need first (network access, a client certificate, an
  ACL grant, access to the node's disk);
- the steps or a test case that shows it;
- any part of a configuration that matters. Never send real keys, certificates with their keys,
  or message payloads.

## What happens next

- We aim to acknowledge a report within 5 business days.
- We confirm the problem, agree on its severity with you and keep you updated while we fix it.
- We publish a GitHub security advisory with the fixed release and credit you, unless you ask us
  not to. Please keep the details private until the advisory is out.

## Supported versions

Ratchet Relay is not production ready yet. Until version 0.1.0, only the latest release and the
`main` branch receive security fixes. This section will list the supported release lines once
0.1.0 is out.
