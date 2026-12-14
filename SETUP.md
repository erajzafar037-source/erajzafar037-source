# How to use this profile kit

## Files
- `README.md` — profile README draft. The profile README repository must be named exactly `erajzafar037-source`.
- `assets/*.svg` — original vector banners for the profile and three leading projects.
- `project-descriptions/repository-about-descriptions.md` — concise repository About descriptions and pinning order.
- `architecture/*.svg` — consistent dark-blue architecture diagrams.

## Publish the profile README
1. Create a **public** GitHub repository named exactly `erajzafar037-source` under your account.
2. Upload `README.md` and the complete `assets/` directory to its root.
3. Commit to the default branch. GitHub will render the README on your profile.

## Add project banners and diagrams
Copy the matching banner SVG into each project's `assets/` directory and reference it near the top of its README, for example:

`![Project banner](assets/aws-rag-banner.svg)`

Copy the corresponding architecture SVG into `docs/` and reference it in the project README:

`![Architecture](docs/aws-rag-architecture.svg)`

The SVG files are editable text vectors. You can modify labels, colors and dimensions in a code editor.

## Important accuracy note
The architecture illustrations are explanatory diagrams derived from the current README-level architecture, not proof of a deployed environment. Keep each project's implementation status, prerequisites and known limitations visible. In particular, do not describe the AWS project as deployed or claim performance metrics without measured results.
