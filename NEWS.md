# 2.4.30

* `manylinux_2_28` builds now come from the Posit CDN
  (https://github.com/rstudio/r-builds), instead of
  https://github.com/r-hub/R/releases.

# 2.4.29

* Add Fedora 45 support.

# 2.4.28

* New `manylinux_2_28` Linux platform, with x86_64 and aarch64 builds
  from https://github.com/r-hub/R/releases.

# 2.4.27

* Almost all installers and source tarballs point to GitHub Releases now.
  The exceptions are R-devel and R-next tarballs and Windows x86_64
  installers pointing to cran.rstudio.com and R-devel and R-next macOS
  installers pointing to mac.cran.dev.

* Resolving a specific version and listing the available versions now
  return the same URL. Before, resolving some old versions (e.g. 1.x
  tarballs and 2.x Windows installers) gave URLs that did not exist.

# 2.4.26

* Update Rtools <= 4.0 locations as well, CRAN moved those, too.

# 2.4.25

* Update locations of old Windows installer, CRAN moved them to the
  archive server.

# 2.4.24

* svn.r-project.org works again, so we use it again instead of
  https://github.com/wch/r-source. Listing R versions and branches does
  not need a GITHUB_TOKEN any more.

# 2.4.23

* Avoid using svn.r-project.org, it does not server HTTP or WEBDAV any
  more. We use https://github.com/wch/r-source instead, so more queries
  need a GITHUB_TOKEN set now.

# 2.4.22

* `resolve()` and `available()` now throw a `NotFoundError` for queries
  that cannot be answered: unknown OS, distro or arch, invalid version,
  or no build for the requested platform. It has
  `code: 'ERVERSIONS_NOT_FOUND'`, so callers can tell these errors apart
  from network errors. `NotFoundError` is exported from the package.

# 2.4.21

* Correctly check last builds for retired distros and error when
  requesting a version past retirement. Also check the first builds.

* Fix potential crashes when trying r-next etc. via HTTP `HEAD` queries.

# 2.4.20

* Avoid cruft in published package.

# 2.4.19

* Add Amazon Linux 2023 as an alias to RHEL 9.

# 2.4.18

* Fedora 42 is now deprecated.

* Add Fedora 44 support.

# 2.4.17

* Debian 12 is now deprecated.

# 2.4.16

* Add manylinux 2.34 amd musllinux 1.2 Linux distros from
  https://github.com/rstudio/r-builds/blob/main/builder/portable-r/README.md

# 2.4.15

Correct download URLs for macOS next and devel builds.

# 2.4.14

* Fix resolving new sonoma arm64 macOS builds.

* New `rver` CLI with `available`, `resolve`, `rtools-versions`, and
  `linux-distros` subcommands. All commands support `--json` for
  machine-readable output.

# 2.4.13

* Retire Fedora 41 for EOL.

* Add P3M support for Ubuntu 26.04.

# 2.4.12

* Add Ubuntu 26.04 support.

# 2.4.11

Internal changes only.

# 2.4.10

* macOS R-devel builds point to the 4.6-branch builds,
  temporarily, because the current R-devel builds
  are not updated and they are also broken.

# 2.4.9

* Download macOS R-devel builds from mac.cran.dev
  (Cloudflare front for mac.r-project.org).

* macOS R-devel resolves to the new Sonoma macOS R
  builds now.

# 2.4.8

* Download macOS R-devel builds from GitHub releases.
  Apparently GitHub Actions runners are now blocked by
  mac.r-project.org.

# 2.4.7

* Support Pop!_OS, aliased to Ubuntu.

# 2.4.6

* Add Debian 13 support.

# 2.4.5

* Add Fedora 43 support.

* Add OpenSUSE 16.0, SLES 15 SP7 and SLES 16.0 support.

# 2.4.4

* Resolution of `next` versions works again now.

# 2.4.3

* Fix Docker image names of Rocky Linux in the list of distros.

# 2.4.2

* Support the `arm64` Windows arch as a synomym of `aarch64`.

# 2.4.1

* Fix date of historic version 0.0.

* Fix download urls in available win aarch64 versions.

* Support listing rtools versions for aarch64 windows.

* Fix non-ascii characters in Linux platform list.

* Allow aarch64 as arch for macos.

# 2.4.0

* Retire OpenSUSE 15.6 & corresponding SUSE Linux Enterprise Server.

* Retire Fedora 39 and 40.

* aarch64 Linux URLs now point to Posit's builds, whenever possible.

* Correct nickname when resolving minor R versions.

* Support RHEL 10 (plus corresponding AlmaLinux and Rocky Linux).

* Correctly report aarch64 PPM support.

* List of R versions now includes historic R versions.

* Support aarch64 Windows versions (@theAeon, #35).

# 2.3.23

* Fix resolution of minor versions, e.g. '4.4' for x86_64 Linux
  builds. Now it does not depend on the order of the versions
  in Posit's `versions.json` file (#34).

# 2.3.22

* Fix typos in the list of Linux platforms, add missing
  Docker container image names.

# 2.3.21

* Add support for Fedora 42.

* Retire Debian 10 and Debian 11.

# 2.3.20

* Resolving for a Linux OS also returns whether PPM has binary pcakages
  for that distro, and in which folder the binaries are located on PPM.

# 2.3.19

* Linux distro data now contains the distro specific part
  of the URL of the PPM binary package repo, if any.

# 2.3.18

* R 4.2.x is mapped to using Rtools42 now, because some
  packages do not work with Rtools40.

# 2.3.17

* Add support for Rtools45, used for R 4.5.0 and later.

# 2.3.16

* Add Fedora 41.

# 2.3.15

* Add OpenSUSE 15.6.

# 2.3.14

* Fix Fedora 40 resolve bug.

# 2.3.13

* Retire Fedora 39, add Fedora 40.

# 2.3.12

* Retire openSUSE 15.4 for EOL.

# 2.3.11

* *Correctly* support Ubuntu 24.04.

# 2.3.10

* Support Ubuntu 24.04.

# 2.3.9

* Support Rtools44, R 4.4.0 and later now requires Rtools44.

# 2.3.8

* Update CRAN download URLs for older R versions.

# 2.3.7

* Work around invalid version numbers in the r-builds version list.

# 2.3.6

* Add support for retired distros for which we have binaries.

# 2.3.5

* Add support for Fedora 39.

# 2.3.4

* Add support for OpenSUSE Leap 15.5.

# 2.3.3

* Prefer using https://cran.rstudio.com URLs, instead of https://*.r-project.org.

# 2.3.2

* Fix dummy object for testing.

# 2.3.1

* Improve the format of the Linux distro list.

# 2.3.0

* `list_linux_distros()` function to return the list of supported Linux
  distros.

# 2.2.8

* Fix available aarch64 Linux versions.

# 2.2.7

* Add support for Debian 12.

# 2.2.6

* Fix macOS x86_64 download URL, moved to new directory.

# 2.2.5

* Fix macOS download URLs.

# 2.2.4

* Fix macOS download URLs. CRAN has moved some versions to another
  server.

# 2.2.3

* Fix Windows download URLs. CRAN has moved some versions to another
  server.

# 2.2.2

* Fix caching mistake for macOS/Windows. The macOS result was saved
  in the Windows cache.

# 2.2.1

* `resolve()` now returns a `nexttype` entry for `next` versions.

* `available()` now returns version numbers for `next` and `devel`
  versions on Linux. It also sets `type` to `patched`, `alpha`, `beta`
  or `RC` for `next` versions.

# 2.2.0

* New `available()` function to list available versions.

* Fix for new x86_65 macOS installer location.

# 2.1.2

* R-next now falls back to RC from patched if patched is not
  available yet, but RC is (#32).

# 2.1.1

* Fix dummy server, to be able to test `rtools_versions()`.

# 2.1.0

* Adjust default cache time limit via the `R_VERSIONS_CACHE_LIMIT`
  environment variable.

# 2.0.0

* New `resolve()` to resolve anything, including Linux builds from
  https://github.com/rstudio/r-builds and
  https://github.com/r-hub/R/releases (#18, #21, #22, #25).

# 1.6.0

* New `r_minor()` to resolve the latest version without a minor branch (#21).

* URL updates for changes in the macOS infrastructure for R 4.3.0.

# 1.5.3

* Fix `r_next_win()` for RC (#19).

# 1.5.2

* Another dummy fix.

# 1.5.1

* Fixed built-in testing dummy.

# 1.5.0

* `r_release_macos()` and `r_release_next()` now have a second argument: 'arch'.
  You can set this to `x86_64` (default) or `arm64`.

# 1.4.0

* New `r_next()` function to query the next release. This can be an
  alpha, beta, RC or pre-release version, or the current patched version
  if no release is in progress (#16).

  New `r_next_win()` and `r_next_macos()` functions to query the installers
  for `r_next()` if they are available. If they are not available, it falls
  back to R-patched installers (#17).

# 1.3.0

* Older oldrel versions: e.g. the release before `r_oldrel()` is
  `r_oldrel(2)`.

# 1.2.0

* Fix detection of the macOS installer version.

# 1.1.0

* New `r_devel()` function to get the (possible future) version number
  of the next R release.

* Fix caching of the list of all releases.

* Fix a caching issue, where the cache could be inadvertently modified
  if queries were running concurrently.

# 1.0.2

* Fix `r_oldrel()` calculation, that was broken on R 4.x.

* Fix `r_release_tarball()` URL for R 4.x.

# 1.0.1

* Now we have a dummy implementation, that does not use the internet,
  for testing. It can be turned on by setting the `NODE_RVERSIONS_DUMMY`
  environment variable to `true`, before `require()`-ing the module.

# 1.0.0

First released version.
