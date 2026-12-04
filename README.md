# awesome-defensive-recon

A short, hand-picked list of tools and references for **defensive** attack-surface work: finding what you expose before someone else does. Every link was loaded when the list was written. Use these only on systems you own or have written permission to test.

Suggestions are welcome. Open an issue or a pull request with the link and one line on why it earns a place. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Domains and subdomains](#domains-and-subdomains)
- [TLS and certificates](#tls-and-certificates)
- [HTTP headers and web hardening](#http-headers-and-web-hardening)
- [Email authentication](#email-authentication)
- [Ports and services](#ports-and-services)
- [Secrets and supply chain](#secrets-and-supply-chain)
- [Vulnerability data](#vulnerability-data)
- [Learning](#learning)
- [My own tools](#my-own-tools)

## Domains and subdomains

- [crt.sh](https://crt.sh) - search Certificate Transparency logs for certificates issued to your domain.
- [DNSViz](https://dnsviz.net) - visualise DNS and DNSSEC problems.
- [OWASP Amass](https://github.com/OWASP/Amass) - attack surface mapping and external asset discovery.
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - self-hosted monitoring for owned domains, including DNS, RDAP registration, TLS and website availability checks.
- [subfinder](https://github.com/projectdiscovery/subfinder) - passive subdomain discovery.
- [theHarvester](https://github.com/laramies/theHarvester) - collect names, emails and hosts from public sources.

## TLS and certificates

- [Qualys SSL Labs Server Test](https://www.ssllabs.com/ssltest/) - deep public TLS report.
- [testssl.sh](https://github.com/drwetter/testssl.sh) - command-line TLS checker you can run yourself.
- [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org) - safe server configs for common servers.
- [Let's Encrypt](https://letsencrypt.org) - free certificates.

## HTTP headers and web hardening

- [Mozilla Observatory](https://observatory.mozilla.org) - grades headers and basic web configuration.
- [securityheaders.com](https://securityheaders.com) - header grade for any public site.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com) - checks a Content-Security-Policy for common mistakes.
- [HSTS Preload](https://hstspreload.org) - submit and check HSTS preload status.
- [MDN: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) - reference for every header.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org) - short, practical guides per topic.
- [security.txt](https://securitytxt.org) - tell researchers how to reach you.

## Email authentication

- [MXToolbox](https://mxtoolbox.com) - look up MX, SPF, DKIM and DMARC records.

## Ports and services

- [Nmap](https://nmap.org) - the standard port and service scanner.

## Secrets and supply chain

- [gitleaks](https://github.com/gitleaks/gitleaks) - find secrets in git history.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - find and verify leaked credentials.
- [Trivy](https://github.com/aquasecurity/trivy) - scan containers, dependencies and config for known issues.
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - security health checks for open-source projects.

## Vulnerability data

- [NVD](https://nvd.nist.gov) - the US National Vulnerability Database.
- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - patch these first.
- [MITRE ATT&CK](https://attack.mitre.org) - knowledge base of adversary tactics and techniques.

## Learning

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - how web tests are structured.

## My own tools

- [4T-RECON](https://github.com/DevAbdelfatah/4T-RECON) - DNS, TLS and HTTP audit CLI with severity-ranked findings.
- [headgrade](https://github.com/DevAbdelfatah/headgrade) - grade HTTP security headers in one request.
- [web-hardening-guide](https://github.com/DevAbdelfatah/web-hardening-guide) - copy-paste fixes for the findings above.

## License

[MIT](LICENSE)
