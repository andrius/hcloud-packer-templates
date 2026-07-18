# CLAUDE.md

## Overview

Packer templates that build Linux images (snapshots) for Hetzner Cloud. Own fork (github.com/andrius/hcloud-packer-templates), refactored from upstream github.com/jktr/hcloud-packer-templates to target manjaro and manjaro-sway on-demand cloud dev environments.

## Stack

HashiCorp Packer (HCL2). Templates: `manjaro.pkr.hcl`, `manjaro-base.pkr.hcl`, `ubuntu.pkr.hcl`. Provisioning helpers under `files/`; `packer-manifest.json` records past builds.

## Build

- Requires `packer` installed and `HCLOUD_TOKEN` exported.
- `packer build manjaro.pkr.hcl` (or `ubuntu.pkr.hcl`).

Last commit: 2024-10-10.
