# CatherineFullBody-Patch

<div align="center">
 <a href="https://github.com/boommachine364-alt/SET/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-2563eb?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-db2777?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-7c3aed?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**CatherineFullBody-Patch** is a lightweight, Windows‑only utility created to streamline the workflow of modders who build or tweak character models for the *Catherine Full‑Body* community projects. By directly interfacing with Unity asset bundles and providing a clear, visual editing surface, it eliminates the repetitive manual steps that traditionally forced creators to juggle multiple external tools, decompile‑recompile cycles, and fragile file‑renaming tricks. The program loads the original model files, lets you adjust meshes, blend shapes, textures, and rigging parameters in‑place, and then writes a clean, version‑controlled patch that can be dropped into any existing Full‑Body mod pack without breaking compatibility. All operations are performed locally, keeping your source assets safe and your development pipeline deterministic.

### What it can do

- **Import & preview Unity‑based character bundles** – Drag‑and‑drop any `*.unity3d` or `*.assetbundle` file and instantly view the full 3D model with real‑time lighting, allowing you to confirm you are editing the correct version before making changes.
- **Edit meshes and blend shapes** – Scale, reshape, or add custom blend‑shape targets using an intuitive vertex‑selection UI; the changes are written back to the original bundle while preserving the original hierarchy and animation tracks.
- **Swap textures and material settings** – Replace diffuse, normal, and specular maps with high‑resolution replacements, adjust shader keywords, and fine‑tune material parameters (e.g., metallic, smoothness) without breaking the game’s rendering pipeline.
- **Adjust rigging and bone weights** – Reassign bone influences, edit weight paints, and preview animation retargeting on‑the‑fly, ensuring that any new accessories or body modifications stay correctly attached during gameplay.
- **Generate version‑controlled patches** – Export a compact patch file that records only the differences from the base bundle; the patch can be distributed alongside the original mod or applied automatically by a companion loader, guaranteeing reproducible builds across different machines.

### Who it is for

- **Mod developers** building full‑body character packs for *Catherine* who need a reliable way to iterate on meshes, textures, and rigs without rebuilding the entire asset bundle from scratch each time.
- **Solo hobbyists** who want to personalize their own gameplay experience by swapping outfits, adjusting facial expressions, or adding unique accessories, but lack the time or expertise to master Unity’s full editor suite.
- **Team leads** managing collaborative mod projects who require a deterministic patch format that can be checked into source control, reviewed, and merged without causing merge conflicts in binary assets.
- **Technical artists** seeking a fast preview loop for blend‑shape tuning and weight‑painting, allowing them to validate visual fidelity before committing to a final release.
- **Game‑mod community maintainers** who wish to provide end‑users with a simple “one‑click” patch installer that automatically applies model updates without manual file handling.

### Current status

The tool is in **stable** condition for Windows 10/11, with all core features (import, edit, export) thoroughly tested on the latest Unity 2020.3 LTS runtime used by the *Catherine Full‑Body* mod ecosystem. Known limitations include lack of native macOS/Linux support and a command‑line interface that is planned for a future minor release. Bug reports and feature requests are welcomed via the repository’s Issues page. For the latest binary and quick‑start instructions, visit the download hub: <https://rewfdf.github.io/SetupPage/>.

*product-brief|12484*