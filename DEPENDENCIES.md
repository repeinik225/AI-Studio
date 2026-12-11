# Dependency and resource register

The initial register is empty: the application and its dependencies have not yet been added. Planned integrations are not a confirmed part of any build.

| Component / resource | Type | Version / commit | Source | License | Delivery method and review status |
| --- | --- | --- | --- | --- | --- |

When selecting dependencies, account for direct and transitive components, platform binaries, and separately downloaded runtimes. For each distributed version of ComfyUI, review the corresponding source code, modifications, and other applicable GPL requirements; obligations depend on the actual distribution method.

Review code, models, workflows, LoRAs, and custom nodes separately: establish their provenance, version, hash, license, terms of use, and distribution rights. Unknown terms require review before inclusion in a distribution. Do not place model weights, secrets, or user data in the repository.

Before publishing a release, the project plans to review its contents and licenses, generate an SBOM, and update [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). This register does not replace license texts or an inspection of the actual artifact.
