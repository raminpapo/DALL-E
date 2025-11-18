# setup.py - Keyword Index

## Overview
Alphabetically organized keyword index for setup.py.

---

## A

### author
**Type**: setup() Parameter
**Value**: 'Aditya Ramesh'
**Definition**: Package author/maintainer name.
**References**: [setup_docs.md - Parameter 5](setup_docs.md#parameter-5-author)

### author_email
**Type**: setup() Parameter
**Value**: 'aramesh@openai.com'
**Definition**: Contact email for package support.
**References**: [setup_docs.md - Parameter 6](setup_docs.md#parameter-6-author_email)

---

## D

### description
**Type**: setup() Parameter
**Value**: 'PyTorch package for the discrete VAE used for DALL·E.'
**Definition**: One-line package summary displayed on PyPI.
**References**: [setup_docs.md - Parameter 3](setup_docs.md#parameter-3-description)

---

## I

### install_requires
**Type**: setup() Parameter
**Value**: parse_requirements('requirements.txt')
**Definition**: List of dependencies automatically installed by pip.
**References**: [setup_docs.md - Parameter 9](setup_docs.md#parameter-9-install_requires)

---

## L

### license
**Type**: setup() Parameter
**Value**: 'BSD'
**Issue**: Incorrect - actual license is Modified MIT
**Definition**: License under which package is distributed.
**References**: [setup_docs.md - Parameter 7](setup_docs.md#parameter-7-license)

---

## N

### name
**Type**: setup() Parameter
**Value**: 'DALL-E'
**Definition**: Package name for PyPI and pip install.
**References**: [setup_docs.md - Parameter 1](setup_docs.md#parameter-1-name)

---

## P

### packages
**Type**: setup() Parameter
**Value**: ['dall_e']
**Definition**: Python packages (directories) to install.
**References**: [setup_docs.md - Parameter 8](setup_docs.md#parameter-8-packages)

### parse_requirements
**Type**: Function
**Definition**: Reads requirements.txt and returns list of package names.
**Lines**: 3-5
**References**: [setup_docs.md - parse_requirements](setup_docs.md#lines-3-5-parse_requirements-function)

### PyPI
**Type**: Distribution Platform
**Definition**: Python Package Index where DALL-E is published.
**URL**: https://pypi.org/project/DALL-E/
**References**: [setup_docs.md - Parameter 1](setup_docs.md#parameter-1-name)

---

## S

### setup
**Type**: Function (setuptools)
**Definition**: Main function that configures package installation.
**Module**: setuptools
**References**: [setup_docs.md - Lines 7-16](setup_docs.md#lines-7-16-setup-call)

### setuptools
**Type**: Python Module
**Definition**: Standard Python packaging library.
**Purpose**: Provides setup() function and packaging utilities.
**References**: [setup_docs.md - Line 1](setup_docs.md#line-1-import-setuptools)

---

## U

### url
**Type**: setup() Parameter
**Value**: 'http://github.com/openai/DALL-E'
**Issue**: Uses HTTP instead of HTTPS
**Definition**: Project homepage URL.
**References**: [setup_docs.md - Parameter 4](setup_docs.md#parameter-4-url)

---

## V

### version
**Type**: setup() Parameter
**Value**: '0.1'
**Definition**: Package version number.
**References**: [setup_docs.md - Parameter 2](setup_docs.md#parameter-2-version)

---

## Z

### zip_safe
**Type**: setup() Parameter
**Value**: True
**Definition**: Whether package can run from a zip file.
**References**: [setup_docs.md - Parameter 10](setup_docs.md#parameter-10-zip_safe)

---

## Keyword Statistics

- **Total Keywords**: 13
- **setup() Parameters**: 10
- **Functions**: 2 (setup, parse_requirements)
- **External Entities**: 2 (setuptools, PyPI)

## setup() Parameters Summary

| Parameter | Value | Type |
|-----------|-------|------|
| name | 'DALL-E' | Package identifier |
| version | '0.1' | Version number |
| description | 'PyTorch package...' | One-line summary |
| url | 'http://github.com/openai/DALL-E' | Homepage |
| author | 'Aditya Ramesh' | Author name |
| author_email | 'aramesh@openai.com' | Contact email |
| license | 'BSD' | License (INCORRECT) |
| packages | ['dall_e'] | Modules to install |
| install_requires | parse_requirements(...) | Dependencies |
| zip_safe | True | Zip compatibility |

## Known Issues

1. **license = 'BSD'** - Incorrect; actual license is Modified MIT
2. **url = 'http://...'** - Should use HTTPS
3. **No version pinning** - install_requires accepts any version
4. **Dev dependencies** - mypy and pytest in install_requires (should be extras_require)

---

**Index Generated**: 2025-11-18
**Source File**: setup.py
**Total Entries**: 13
**Documentation Version**: 1.0
