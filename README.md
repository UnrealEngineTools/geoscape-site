<img src="https://raw.githubusercontent.com/UnrealEngineTools/.github/main/profile/assets/geoscape-banner.svg" alt="GeoScape · Website & documentation" width="100%">

# GeoScape · Website & documentation

Bring real places into Unreal Engine. GeoScape turns geographic coordinates, elevation, buildings, and roads into an environment you can build on.

**[Explore GeoScape](https://geoscape.unrealtools.com) · [Read the docs](https://geoscape.unrealtools.com/docs) · [Community](https://github.com/UnrealEngineTools/.github/discussions)**

## From coordinates to a world

1. **Choose a location** and the area you want to build.
2. **Bring in geographic data** for terrain, buildings, and roads.
3. **Continue in Unreal** using the documented world-building workflow.

Read the product documentation for supported versions, requirements, data coverage, and World Partition setup. Map data quality and availability vary by location. The banner uses conceptual contour artwork, not a generated terrain capture.

## Inside the repository

This repository contains the public GeoScape website and documentation. Product plugin distribution is handled separately through the official product page.

| Entry | Purpose |
| :--- | :--- |
| `index.html` | Product overview |
| `docs.html` | Installation, first build, configuration, APIs, and data sources |
| `success.html` | Existing post-purchase information page |

```bash
python -m http.server 8080
```

Open [localhost:8080](http://localhost:8080). See [Development & deployment](DEVELOPMENT.md) for the existing publishing workflow.

## Data attribution

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), under the ODbL. Elevation sources and their requirements are described in the [GeoScape documentation](https://geoscape.unrealtools.com/docs). Review these requirements for your intended use.


## Contribute or get help

- [Report a documentation or website issue](https://github.com/UnrealEngineTools/uet-geoscape-site/issues/new/choose).
- Read the [contribution guide](https://github.com/UnrealEngineTools/.github/blob/main/CONTRIBUTING.md) before proposing a change.
- Use [Support](https://github.com/UnrealEngineTools/.github/blob/main/SUPPORT.md) for product questions and purchase support.
- Report vulnerabilities privately using [Security](https://github.com/UnrealEngineTools/.github/blob/main/SECURITY.md).

Part of [Unreal Engine Tools](https://github.com/UnrealEngineTools). Independent of Epic Games; not affiliated with or endorsed by Epic Games. Public website source does not grant a license to the commercial plugins.
