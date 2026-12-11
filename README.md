# KServe documentation

This repository pins the KServe source that the LLMInferenceService guide describes. `kserve/` is a git submodule whose recorded commit is the exact version the guide was written against, so every commit here pairs a version of the documentation with the code it describes.

## Updating to a new upstream version

1. Pull the upstream changes in the submodule: `git -C kserve pull --ff-only`
2. Compare what changed since the pinned commit: `git diff --submodule=log kserve`
3. Update the documentation in `documentation/` to match.
4. Commit the documentation and the new pin together: `git add kserve documentation && git commit`
