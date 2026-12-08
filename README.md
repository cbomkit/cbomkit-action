# CBOMkit-action

GitHub Action to generate CBOMs. CBOMkit-action identifies all project modules contained in a github repository, scans the corresponding source code and produces a CBOM object per module. A project module is a part of a repo that can be used independently of other modules and may be published as a separate package. CBOMkit-action also generates a consolidated CBOM file that contains all crypto findings for the entire repository.

All CBOM objects can be  uploaded as json files in a github workflow artifact. This artifact is a zip file (`CBOM.zip`) that contains all CBOMs. For a particular package module the CBOM file is `cbom-<package_name>.json. The overall CBOM is named `cbom.json`. 

## Usage

Create a yaml file with a name of your choice in `.github/workflows`. The following example specifies the CBOM generation for a Java repository built with maven. 

```yaml
on:
  workflow_dispatch:

jobs:
  cbom-scan:
    runs-on: ubuntu-latest
    name: CBOM generation
    permissions:
      contents: write
      pull-requests: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5
      - name: Build with Maven
        # When scanning Java code, the build should be completed beforehand
        run: mvn -B clean package -DskipTests
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      - name: Create CBOM
        uses: cbomkit/cbomkit-action@<VERSION>
        id: cbom
        env:
          CBOMKIT_LANGUAGES: java, python # any subset of java, python, csharp
      - name: Commit changes to new branch
        # Allows persisting the CBOMs after job completion and
        # sharing them with another job in the same workflow.
        uses: actions/upload-artifact@v4
        with: 
          name: "CBOM"
          path: ${{ steps.cbom.outputs.pattern }}
          if-no-files-found: warn 
```

> [!NOTE]
> For java repositories, the precision and the quality of generated CBOM depends
> on the scanner's ability to resolve symbols defined in the dependencies. We
> therefore recommend to build all java code prior to scanning as shown in above
> example. `cbomkit-action` auto-constructs a list of directories used by the
> scanner to search for java dependencies (jar/zip files). By default, this list
> contains the project directory (cloning target) and the maven/gradle default
> repository path. The scanning option `CBOMKIT_JAVA_JAR_DIR` allows to append
> an additional path expression to the default list. This expression may contain
> wildcards (`*`) to denote arbitrary directories.

### Parameters

CBOMkit-action requires the following parameters passed as enviroment variables.  If run in a workflow, these variables are automatically set by the checkout step.

- `GITHUB_WORKSPACE`: Mandotory root directory of the cloned repository.
- `GITHUB_OUTPUT`: Mandatory filename containing the name pattern of the CBOM files used by uploader.
- `GITHUB_SERVER_URL`: (Optional) Github server url. Will be used to set the gitUrl property in the CBOM metadata which is used by CBOMkit viewer.
- `GITHUB_REPOSITORY`: (Optional) Github repository name. Will be used to set the
 gitUrl property in the CBOM metadata which is used by CBOMkit viewer. gitUrl metadata property = GITHUB_SERVER_URL + "/" + GITHUB_REPOSITORY.
- `GITHUB_REF_NAME`: (Optional) Github ref name. Will be used to set the revision (branch)  property in the CBOM metadata which is used by CBOMkit viewer.
- `GITHUB_SHA`: (Optional) Github commit SHA value. The first 7 characters will be used to set the commit property in the CBON metadata which is used by CBOMkit viewer.

### Scanning Options

CBOMkit-action's behavior can be controlled via the following additional environment variables.

- `CBOMKIT_OUTPUT_DIR`: (Optional) Output directory for CBOM files. Defaults to "cbom" if not set.
- `CBOMKIT_EXCLUDE`: (Optional) Comma-separated list of java regex patterns. Matches the first occurrence of a pattern in source file/dir paths relative to the GITHUB_WORKSPACE. Files/dirs are excluded from scanning if any of the patterns match. By default, CBOMKit excludes test files from scanning. Setting CBOKKIT_EXCLUDE overrules this default. Setting CBOMKIT_EXCLUDE to an empty string turns off exclusion resulting in a complete scan of all source files. 
- `CBOMKIT_LANGUAGES`: (Optional) Comma-separated list of programming languages to scan. White-space will be ignored. If set, only specified programming languages will be scanned. By default, all supported languages are scanned. Supported values are `java`, `python`, and `csharp`; `go` is no longer supported and will be skipped with a warning.
- `CBOMKIT_GENERATE_MODULE_CBOMS`: (Optional) Generate CBOMs for project modules. Default value is `true`.
- `CBOMKIT_WRITE_EMTPY_CBOMS`: (Optional) Also write CBOMs with 0 findings. Default value is `true`.
- `CBOMKIT_JAVA_REQUIRE_BUILD`: (Optional) Java scans will terminate with an error if java files were found **and** the repo was not built prior to scanning. Default value is `true`. Setting it to `false` allows source-only scans of java repos with potentially lower accuracy.
- `CBOMKIT_JAVA_JAR_DIR`: (Optional) CBOMkit-action auto-constructs a list of jar/zip files to be considered for scanning. This option allows the specification of an additional directory for jar/zip files specific to the crypto library.

## Supported languages and libraries

CBOMkit-action scans Java, Python, and C# repositories using the standalone
[Sonar Cryptography library](https://github.com/cbomkit/sonar-cryptography/packages/3449565).[^go-support]

| Language | Cryptographic Library                                                                         | Coverage | 
|----------|-----------------------------------------------------------------------------------------------|----------|
| Java     | [JCA](https://docs.oracle.com/javase/8/docs/technotes/guides/security/crypto/CryptoSpec.html) | 100%     |
|          | [BouncyCastle](https://github.com/bcgit/bc-java) (*light-weight API*)                         | 100%[^1] |
| Python   | [pyca/cryptography](https://cryptography.io/en/latest/)                                       | 100%     |
| C#       | [System.Security.Cryptography](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography) | In development[^2] |

[^1]: We only cover the BouncyCastle *light-weight API* according to [this specification](https://javadoc.io/static/org.bouncycastle/bctls-jdk14/1.80/specifications.html)
[^2]: C# support uses an [ANTLR grammar for C# 7](https://github.com/antlr/grammars-v4/tree/master/csharp). See the [Sonar Cryptography release notes](https://github.com/cbomkit/sonar-cryptography/releases/tag/1.8.0) for details on C# detection.
[^go-support]: Go scanning is excluded from the standalone library to avoid redistributing the
    SSAL-licensed SonarGo analyzer.

## Build

> To build CBOMkit-action, you need access to the `com.ibm:sonar-cryptography-lib` dependency in
> [GitHub Packages](https://github.com/cbomkit/sonar-cryptography/packages/3449565).
> Using GitHub Packages requires you to authenticate with a GitHub account using a personal
> access token with the `read:packages` scope. Add a server entry with the id `github` to your
> `~/.m2/settings.xml` as explained [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry#authenticating-to-github-packages).

```shell
mvn clean package
```

This produces `CBOMkit-action.jar` in the project root, which is used by the [Dockerfile.base](Dockerfile.base).

## License

The independently authored code in this repository is licensed under the [Apache License 2.0](LICENSE.txt).
`CBOMkit-action.jar` bundles third-party components, including SonarSource components licensed
under the GNU LGPL version 3. The JAR includes `META-INF/THIRD-PARTY-NOTICES.txt`, which
describes the bundled components and where to find their licenses and sources, and
`META-INF/THIRD-PARTY.txt`, which lists every bundled Maven dependency with its license.
