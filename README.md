# Official Guava documentation-script lab

Researcher-owned lab containing byte-identical copies of the relevant
`google/guava` master and `gh-pages` scripts:

- `util/update_snapshot_docs.sh`
- `mvnw`
- `.mvn/wrapper/maven-wrapper.properties`
- `updaterelease.sh`
- `_util/util.sh`

The workflow rewrites only the hardcoded `google/guava` Git URL to this
researcher-owned repository, then invokes the exact official documentation
script. A benign or modified Maven wrapper JAR is present at
`.mvn/wrapper/maven-wrapper.jar` to simulate the artifact normally supplied by
the Maven build dependency path.

This repository contains synthetic data only.
