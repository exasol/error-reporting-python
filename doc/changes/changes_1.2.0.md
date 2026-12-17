# 1.2.0 - 2026-12-17

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| black | CVE-2026-114134 | 25.12.0 | 26.10.1 |
| black | PYSEC-2026-2120 | 25.12.0 | 26.3.0 |
| black | PYSEC-2026-2121 | 25.12.0 | 26.3.1 |
| certifi | PYSEC-2026-4320 | 2026.1.4 | 2026.10.18 |
| cryptography | GHSA-537c-gmf6-5ccf | 46.0.4 | 48.0.1 |
| cryptography | PYSEC-2026-2141 | 46.0.4 | 46.0.5 |
| cryptography | PYSEC-2026-35 | 46.0.4 | 46.0.6 |
| cryptography | PYSEC-2026-3552 | 46.0.4 | 50.0.0 |
| cryptography | PYSEC-2026-3553 | 46.0.4 | 49.0.0 |
| cryptography | PYSEC-2026-3554 | 46.0.4 | 49.0.0 |
| cryptography | PYSEC-2026-36 | 46.0.4 | 46.0.7 |
| filelock | CVE-2026-112909 | 3.20.3 | 4.2.1 |
| filelock | CVE-2026-112910 | 3.20.3 | 4.2.1 |
| filelock | CVE-2026-144333 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144334 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144335 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144336 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144338 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144339 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144340 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144342 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144352 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144353 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144381 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144382 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144383 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144384 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144385 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144386 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144387 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144388 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144389 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144391 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144392 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144393 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144394 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144395 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144403 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144404 | 3.20.3 | 4.3.0 |
| filelock | CVE-2026-144405 | 3.20.3 | 4.2.12 |
| idna | PYSEC-2026-215 | 3.11 | 3.15 |
| msgpack | CVE-2026-114613 | 1.1.2 | 1.2.3 |
| msgpack | PYSEC-2026-3625 | 1.1.2 | 1.2.1 |
| pip | PYSEC-2026-196 | 26.0.1 | 26.1.2 |
| pip | PYSEC-2026-2875 | 26.0.1 | 26.1 |
| pip | PYSEC-2026-2876 | 26.0.1 | 26.1 |
| pip | PYSEC-2026-3721 | 26.0.1 | 26.2 |
| pip | PYSEC-2026-3721 | 26.0.1 | 26.2.0 |
| pygments | PYSEC-2026-2987 | 2.19.2 | 2.20.0 |
| pylint | CVE-2026-114608 | 4.0.4 | 4.0.9 |
| pytest | PYSEC-2026-1845 | 7.4.4 | 9.0.3 |
| requests | PYSEC-2026-2275 | 2.32.5 | 2.33.0 |
| soupsieve | CVE-2026-126190 | 2.8.3 | 4.0.0 |
| soupsieve | CVE-2026-126191 | 2.8.3 | 3.0.2 |
| soupsieve | CVE-2026-126192 | 2.8.3 | 2.10.0 |
| soupsieve | CVE-2026-126193 | 2.8.3 | 3.0.2 |
| soupsieve | PYSEC-2026-3071 | 2.8.3 | 2.8.4 |
| soupsieve | PYSEC-2026-3072 | 2.8.3 | 2.8.4 |
| soupsieve | PYSEC-2026-4170 | 2.8.3 | 2.9.0 |
| soupsieve | PYSEC-2026-4171 | 2.8.3 | 2.9.0 |
| urllib3 | PYSEC-2026-141 | 2.6.3 | 2.7.0 |
| urllib3 | PYSEC-2026-142 | 2.6.3 | 2.7.0 |
| urllib3 | PYSEC-2026-4175 | 2.6.3 | 2.8.0 |
| urllib3 | PYSEC-2026-4176 | 2.6.3 | 2.8.0 |
| urllib3 | PYSEC-2026-4177 | 2.6.3 | 2.8.0 |
| virtualenv | CVE-2026-113714 | 20.36.1 | 21.14.9 |
| virtualenv | CVE-2026-113717 | 20.36.1 | 21.14.9 |
| virtualenv | CVE-2026-113718 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4011 | 20.36.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4012 | 20.36.1 | 21.7.11 |
| virtualenv | PYSEC-2026-4013 | 20.36.1 | 21.7.13 |
| virtualenv | PYSEC-2026-4014 | 20.36.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4372 | 20.36.1 | 21.14.10 |
| virtualenv | PYSEC-2026-4374 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4375 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4378 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4379 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4380 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4381 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4382 | 20.36.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4384 | 20.36.1 | 21.14.7 |
| virtualenv | PYSEC-2026-4385 | 20.36.1 | 21.14.4 |
| virtualenv | PYSEC-2026-4386 | 20.36.1 | 21.14.2 |
| virtualenv | PYSEC-2026-4387 | 20.36.1 | 21.14.2 |

* #76: Fixed vulnerabilities by updating dependencies
* #79: Fixed vulnerabilities by updating dependencies, increased `pytest` upper limit, and updated to PTB 7.0.0

## Refactorings

* #78: Removed unneeded requests pin as pysonar removed their pinning
* #81: Replaced version.py with version from package
* #83: Updated `exasol-toolbox` to 8.1.1
* #85: Re-enabled `check-workflows` in `checks.yml` and updated to `exasol-toolbox` 9.0.0
* #90: Updated to `exasol-toolbox` 10.0.0
* #97: Removed support for Python 3.10 and updated to exasol-toolbox version 12.0.0
* Removed support for Python < 3.11.5 and update exasol-toolbox to 13.0.0
* #103: Switched to Trusted Publishing

## Dependency Updates

### `dev`

* Updated dependency `exasol-toolbox:5.1.1` to `14.0.1`
* Removed dependency `prysk:0.20.0`
* Updated dependency `pytest:7.4.4` to `9.2.0`
