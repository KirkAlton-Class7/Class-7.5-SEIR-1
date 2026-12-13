# SEIR coursework and source record

The [homework guide](README.md) opens Kirk’s weekly submissions and completed labs. The two week-B and week-7 repositories also had independent versions. Each version has its own directory and can be opened on its own.

| Exercise | Homework submission | Standalone submission | Differences at import |
|---|---|---|---|
| Week-B BAM | [Homework](TheoU_7.5_BaM_weekB/README.md) | [Standalone](standalone-variants/week-b-bam/README.md) | Three of five standalone files matched the homework version. The README and ignore rules differed. |
| Week-7 static website | [Homework](week-7-static-website/README.md) | [Standalone](standalone-variants/week-7-static-website/README.md) | Fourteen of 20 standalone files matched. The Terraform settings, provider lock, README and ignore rules account for the differences. The homework version also has three additional files. |

## Verified source snapshots

| Original repository and commit | Destination | Source paths present | Byte-identical files |
|---|---|---:|---:|
| [Class-7.5-SEIR-Homework at 9ee8cb29](https://github.com/KirkAlton-Class7/Class-7.5-SEIR-Homework/commit/9ee8cb29ed3224ed06e21f82d19f6c9f1b2f7e7a) | [coursework](./) | 865 / 865 | 859 |
| [TheoU_7.5_BaM_weekB at 87a300b4](https://github.com/KirkAlton-Class7/TheoU_7.5_BaM_weekB/commit/87a300b49bb76b0fe694b17aa707db61cf7bc96f) | [standalone week-B BAM](standalone-variants/week-b-bam/) | 5 / 5 | 4 |
| [week-7-static-website at 4b3fe7c2](https://github.com/KirkAlton-Class7/week-7-static-website/commit/4b3fe7c2bf6cd7e7ff6b7ab14edabcdac7cc8f43) | [standalone week-7 website](standalone-variants/week-7-static-website/) | 20 / 20 | 20 |

Verification compared each source path, Git blob ID and file mode. All 890 file modes match. Six README files were adapted for the new location. The homework logo inventory uses a repository-relative source directory. The Terraform implementations, lockfiles, tests, images and both lab RIKBs match their source bytes.

The table covers files tracked at the three named Git commits. Historical lab snapshots still describe the original standalone checkout and the dates of its infrastructure checks. Branch-wide repository intelligence lives in the [root RIKB](../rikb/README.md).
