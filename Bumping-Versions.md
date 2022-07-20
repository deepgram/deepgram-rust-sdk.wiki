*A guide on when to bump versions*

Bumping involves increasing a field by 1, then resetting all lesser fields.
This can be done using the `cargo set-version --bump <BUMP>` command from [`cargo-edit`](https://crates.io/crates/cargo-edit).
There is no need to bump major, minor, or patch if a bump of an equal or higher level has already occurred since last publish.

| Field | When to bump                                                                       | How much to bump                            | What to reset to |
| :---- | :--------------------------------------------------------------------------------- | :------------------------------------------ | :--------------: |
| Major | Within the commit that makes breaking change                                       | 1 higher than the last published version    |       N/A        |
| Minor | Within the commit that makes backwards compatible change                           | 1 higher than the last published version    |        0         |
| Patch | Right after a publish (also make sure to reset alpha)                              | 1 higher than the last published version    |        0         |
| Alpha | Right before merging a PR *iff* some other bump has not already occurred in the PR | 1 higher than what it currently is on `dev` |        1         |

It's okay if this is not followed perfectly.
In that case, make an extra commit that sets the version to what it should be at this point.
It's only critical to make sure the version is correct right before a publish.

**Note:** Until this package reaches version `1.0.0`, `_.x._` serves as the major field
and `_._.x` serves as both the minor and patch fields in the above table.
This is in compliance with [Cargo's SemVer compatibility scheme](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#specifying-dependencies-from-cratesio).
