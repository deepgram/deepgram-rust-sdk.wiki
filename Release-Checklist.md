It would probably be best to automate as much of this as possible, but for now we have this checklist.

1. Merge all changes that should be included in the release into `dev`
2. Update the package version, removing the alpha suffix
3. Wait for the CI checks to pass before proceeding
4. Open then merge a pull request from `dev` into `main`
5. Fast-forward `dev` to `main`
6. Make a lightweight Git tag with the version number (without `v` prefix)
7. Run `cargo package` to generate `target/package/deepgram-[VERSION].crate`
8. Make a release on GitHub for the tag (auto-generated release notes are fine) attaching the `target/package/deepgram-[VERSION].crate` file
9. Run `cargo publish` to publish to [Crates.io](https://crates.io/)
10. On the `dev` branch, run `cargo set-version --bump alpha`, then commit and push the results