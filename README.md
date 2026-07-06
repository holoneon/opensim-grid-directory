# OpenSim Grid Directory

A community-maintained directory of OpenSimulator grids.

This repository provides a simple, open, and transparent source of grid information that can be used by viewers, launchers, websites, and other OpenSim tools.

The goal is to eliminate the need for every viewer or application to maintain its own static list of grids. Instead, applications can retrieve the latest information from a shared directory that is maintained through GitHub pull requests.

## Goals

- Community-maintained
- Open and transparent
- Easy to contribute to
- Human-readable
- Machine-readable
- Viewer independent
- No commercial affiliation requirements

## Repository Structure

```
grids/
    holoneon.json
    example-grid.json

schema/
    grid.schema.json

dist/
    grids.json

README.md
```

- `grids/` contains one JSON file per grid.
- `schema/` contains the JSON schema used for validation.
- `dist/` contains generated files for applications to consume.

## Grid File Example

```{
  "id": "holoneon",
  "name": "Holoneon",
  "login_uri": "http://hg.holoneon.com/",
  "website": "https://holoneon.com",
  "contact": "fiona@pobox.holoneon.com",
  "hypergrid": true,
  "languages": ["en"],
  "description": "OpenSimulator grid with hosted regions and community events.",
  "status_uri": "https://holoneon.com/status",
  "search_uri": "https://holoneon.com/p-search.php",
  "map_uri": "https://holoneon.com/directory",
  "profiles_uri": "https://holoneon.com/profiles",
  "aup_uri" :" "https://holoneon.com/aup"
  "logo": "https://cdn.holoneon.com/ups/holoneon-logo-blnk.png",
  "register_uri": "https://holoneon.com/auth",
  "support_uri": "https://holoneon.com/contact",
  "economy": "Gloebits"
}
```

## Design Principles

This repository intentionally stores only grid-level information.

It does not attempt to catalog:

- Regions
- Parcels
- Users
- Events
- Ratings
- Marketplace listings

Those belong to the individual grids.

## Contributing

Contributions are welcome.

To add your grid:

1. Fork this repository.
2. Create a JSON file inside the `grids/` directory.
3. Validate it against the published schema.
4. Submit a Pull Request.

GitHub Actions may automatically validate submissions before they are merged.

## Intended Uses

Possible consumers include:

- Firestorm OpenSim packages
- Cool VL Viewer
- Singularity
- Standalone launchers
- Web login portals
- Grid directories
- Community websites
- Administrative tools

Any application may consume this data.

## Data Policy

Grid operators remain responsible for the accuracy of their submitted information.

Maintainers reserve the right to reject submissions that are:

- Malformed
- Spam
- Misleading
- Malicious
- Duplicate

The goal is to provide a trustworthy directory for the OpenSimulator community.

## License

Repository contents are licensed under the MIT License unless otherwise noted.

Individual grid names, logos, and trademarks remain the property of their respective owners.


