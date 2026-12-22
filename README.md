# XMLStarlet

Container images with [XMLStarlet](https://xmlstarlet.github.io/), a command-line tool that queries, edits, validates, transforms and formats XML files. It works with XPath, XSLT, DTD, XML Schema (XSD) and RELAX NG. XMLStarlet is compiled from the release tarball on Ubuntu and Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when XMLStarlet publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the XMLStarlet project. Report problems with the image in this repository and XMLStarlet bugs at [xmlstarlet/xmlstarlet](https://github.com/xmlstarlet/xmlstarlet/issues).

Before you use it on files from others, read [Untrusted XML](#untrusted-xml): some commands insert local files into their output when the document asks for it, and no option turns that off.

## Quick start

Print the value of an element. For a file `config.xml` with

```xml
<config>
  <server name="web"><port>80</port></server>
  <server name="api"><port>8080</port></server>
</config>
```

this prints `8080`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/xmlstarlet \
  sel -t -v '/config/server[@name="api"]/port' -n config.xml
```

The entrypoint runs `xmlstarlet` under `tini`, so the command and its options go after the image name. A few more:

```sh
# Change a value in the file itself
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/xmlstarlet \
  ed -L -u '/config/server[@name="api"]/port' -v 9090 config.xml

# Validate files against an XML Schema and list the ones that fail
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/xmlstarlet \
  val --list-bad --xsd order.xsd order1.xml order2.xml

# Indent XML from standard input
docker run --rm -i ghcr.io/randomcontainers/xmlstarlet fo < feed.xml

# Apply an XSLT stylesheet with a parameter
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/xmlstarlet \
  tr page.xsl -s title=Report data.xml > page.html
```

`sel` exits with status 1 when nothing matches and 3 when it cannot parse the file. `val` exits with 1 when a file is not valid. Without a file name the commands read standard input, except `val`, which needs `-` for it.

Running the image without arguments lists the commands, and `<command> --help` lists the options of one. The [user's guide](https://xmlstarlet.github.io/doc/UG/xmlstarlet-ug.html) explains them with examples.

Upstream calls the program `xml`, most Linux distributions call it `xmlstarlet`. The image has both names, so scripts written for either work in it.

### Namespaces

An XPath expression without a prefix only matches elements without a namespace. When the document declares a default namespace, use the prefix `_` for it, or bind your own with `-N`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/xmlstarlet \
  sel -N m=http://maven.apache.org/POM/4.0.0 -t -v /m:project/m:version -n pom.xml
```

## Untrusted XML

An XML document can declare an external entity, which names a file or URL whose content belongs in the document. In XMLStarlet 1.7.0 the default depends on the command:

| Command | Local files named in the document |
|---|---|
| `sel`, `c14n`, `tr` | read, and their content ends up in the document |
| `val` | an external DTD is read; with `--embed` external entities too, and `--err` can print lines of these files |
| `ed`, `fo`, `el`, `pyx` | not read; `ed` and `fo` keep the entity reference as it is |

So `sel` on a document from someone else can print any file that the container's user can read. **There is no option that turns this off.** `--net` only adds network access to it. Upstream tracks the problem in [issue 45](https://github.com/xmlstarlet/xmlstarlet/issues/45).

What you can do:

- Keep files out of reach. Besides the files of the image, the container sees only what you mount, so mount a directory that has nothing but the input, read-only, and turn the network off:

  ```sh
  docker run --rm --network none --user "$(id -u):$(id -g)" -v "$PWD/incoming:/work:ro" \
    ghcr.io/randomcontainers/xmlstarlet sel -t -v //title -n upload.xml
  ```

- Remove the document type declaration first. `fo --dropdtd` does not read external entities, and without their declaration the other commands stop with an error where the document refers to one. This also rejects documents that use entities they define themselves.

  ```sh
  docker run --rm -i ghcr.io/randomcontainers/xmlstarlet fo --dropdtd < upload.xml > clean.xml
  ```

Network access is off by default. On Ubuntu it stays off even with `--net`, because its libxml2 has no HTTP client. On Alpine `--net` turns it on, and some reads of `http://` addresses ignore the setting: everything `tr` loads, the schemas and DTDs given to `val`, the XPath file of `c14n`, and a URL given to `el` or `pyx` as the file name. `--network none` prevents all of them.

An XSLT stylesheet for `tr` can read and write files by itself, so treat one like a script. `ed` has two open memory-safety bugs. One `-u` that matches an element and its descendants, such as `-u '//*'`, triggers the first ([pull request 50](https://github.com/xmlstarlet/xmlstarlet/pull/50)); edits that merge text nodes trigger the second ([issue 51](https://github.com/xmlstarlet/xmlstarlet/issues/51)).

## What is in the image

- `xmlstarlet` in `/usr/local/bin`, and the symbolic link `xml`.
- The distro's libxml2 and libxslt, with the EXSLT functions. `xmlstarlet --version` prints their versions.

Not included: the man page and the user's guide. The configure flags are in `/usr/local/share/randomcontainers/xmlstarlet/buildinfo`.

## Default or slim

XMLStarlet's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is an XMLStarlet release such as `1.7.0`. `<minor>` and `<major>` are its shorter forms, `1.7` and `1`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current XMLStarlet version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

All commands print to standard output, except `ed -L`, which overwrites the input file. It needs write access to the file and keeps its owner and permissions. When it cannot write the file, it still exits with status 0.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new XMLStarlet release and are rebuilt when the base image changes. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/xmlstarlet:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

With `curl` in the image, a script can fetch a feed and query it in one container. On Alpine, start from `slim-alpine` and use `apk add --no-cache curl`. The entrypoint is `["tini", "--", "xmlstarlet"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new XMLStarlet releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/xmlstarlet/` holds the version, the source URL, the build options, the license files and `runtime-deps`, the list of distro packages XMLStarlet needs at run time, which are libxml2 and libxslt.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/xmlstarlet:latest \
  --repo randomcontainers/xmlstarlet --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/xmlstarlet:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/xmlstarlet
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/xmlstarlet:latest --format '{{ json .SBOM }}'
```

XMLStarlet publishes a `.sha256` file next to its release tarball but no signatures. Before compiling, the build checks the tarball against the SHA-256 recorded in `package.yml`. After compiling, it runs XMLStarlet's own test suite with the libxml2 and libxslt of the image. The SBOM covers distro packages only. XMLStarlet's version is in `/usr/local/share/randomcontainers/xmlstarlet/version`, and the tarball's SHA-256 is in `buildinfo` next to it.

## Updates

The project checks the releases of [xmlstarlet/xmlstarlet](https://github.com/xmlstarlet/xmlstarlet/releases) several times a day. A release is picked up once it is 24 hours old. Its tarball is checked against the `.sha256` file of the release, the new version and the tarball's SHA-256 are committed to `package.yml`, and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes, including those for libxml2 and libxslt, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t xmlstarlet:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs.

## Licenses

XMLStarlet is licensed under the MIT license, copyright Mikhail Grushinskiy. Some of its code is based on two other projects. The `tr` command and the sorting in `sel` come from libxslt, whose license is the MIT license with an added clause that the author's name may not be used in advertising without permission (SPDX `X11`). The `c14n` command and the escaping of text come from libxml2, which is under the MIT license. XMLStarlet's tarball has neither license text, so this repository has them in [`licenses/`](licenses).

`/usr/local/share/randomcontainers/xmlstarlet/licenses/` has XMLStarlet's `COPYING`, `NOTICES`, which collects the license comment of each source file that has one, and `COPYING.libxslt` and `COPYING.libxml2`. The image's license label is `MIT AND X11`. The Ubuntu and Alpine packages in the image keep their own licenses. The SBOM lists them.

`/usr/local/share/randomcontainers/xmlstarlet/source` has the URL of the tarball each image was built from. The build applies no patches.

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
