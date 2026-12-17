# Unreleased

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

## Security Issues

* #76: Fixed vulnerabilities by updating dependencies
* #79: Fixed vulnerabilities by updating dependencies, increased `pytest` upper limit, and updated to PTB 7.0.0

## Refactoring

* #78: Removed unneeded requests pin as pysonar removed their pinning
* #81: Replaced version.py with version from package
* #83: Updated `exasol-toolbox` to 8.1.1
* #85: Re-enabled `check-workflows` in `checks.yml` and updated to `exasol-toolbox` 9.0.0
* #90: Updated to `exasol-toolbox` 10.0.0
* #97: Removed support for Python 3.10 and updated to exasol-toolbox version 12.0.0
* Removed support for Python < 3.11.5 and update exasol-toolbox to 13.0.0

## Refactorings

* #103: Switched to Trusted Publishing
