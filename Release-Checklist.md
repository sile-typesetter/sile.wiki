1. **Make sure the [[Test Suite]] passes.** :warning:

    If the current `master` branch is not passing any of the required remote CI tests or fails locally you should not be even starting the release steps.

    At this stage you are encouraged to use the `make prerelease` target at will to make sure _everything_ runs as expected.

1. **Start clean.** :new:

    These steps are drastic but recommended. Don't run them if you have uncommitted work in your repository!

    ```sh
    git checkout master
    git fetch --all
    git reset --hard upstream/master
    ```

1. **Fetch the tooling used for cutting releases.** :wrench:

    You need this Javascript baggage to generate the ChangeLog and other stuff that will happen automatically while making the release. No you may not fake it by hand.

    ```sh
    npm install
    ```

1. **Make autoconf tools happy.** :boot:

    ```sh
    ./bootstrap.sh
    ./configure
    ```

1. **Cut the release.** :label:

    This will bump the release version, update the ChangeLog, and tag the corresponding commit.

    ```sh
    make release-preview
    make release
    ```

    The release version number will be guessed automatically based on commit messages since the last release. To override this if the preview doesn't look good add `RELTYPE=patch`, `RELTYPE=minor`, or `RELTYPE=major` for other version bump types.

1. **Push tag.** :arrow_up:

    Temporarily disable "include administrators" in master branch [protection](https://github.com/sile-typesetter/sile/settings/branch_protection_rules/15545464)

    ```sh
    # Pushes both branch and tags at once
    git push upstream --tags :
    ```

1. **Update website.** :newspaper:

    * [ ] Copy PDF manual to [website repository](https://github.com/sile-typesetter/sile-typesetter.github.io), symlink to latest, update link in menu, commit, push.
    * [ ] Copy changelog and massage the significant bits into a blog post about the release.

1. **Update any distros we can.** :hammer:

    * [ ] Submit Arch Linux out-of-date flag on [sile package](https://aur.archlinux.org/packages/sile) (@alerque can update).
    * [ ] Submit update to [Void Linux package](https://github.com/void-linux/void-packages/tree/master/srcpkgs/sile).
    * [ ] Submit update to [Homebrew formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/sile.rb).
    * [ ] Submit update to [NixOS package](https://github.com/NixOS/nixpkgs/blob/69d58ee24506e2b3b5aff347ae3b0791110340ec/pkgs/tools/typesetting/sile/default.nix).
	* [ ] Build and push to Docker Hub `make docker-build-push DOCKER_TAG=v0.11.1`
    * [ ] Ping other distro managers ([repology](https://repology.org/project/sile/versions)).

1. **Let the world know.** :loudspeaker:

    Twitter, etc.

1. **Pave the way for the next release.** :checkered_flag:

    * Review [milestones](https://github.com/sile-typesetter/sile/milestones?direction=asc&sort=title&state=open), move any postponed issues to next release, close current release, rename next `*.x` milestone to next version number, add new `*.x` milestone for non-planned issues.

1. **Eat cake.** :cake:

----

See full [release checklist](https://github.com/sile-typesetter/sile/wiki/Release-Checklist) for howto, this is just a checklist version:

----

Previous: [release vX.Y.Z](https://github.com/sile-typesetter/sile/releases/tag/vX.Y.Z), checklist #NNNN.
<a href="https://repology.org/project/sile/versions"><img align="right" alt="Packaging status" src="https://repology.org/badge/vertical-allrepos/sile.svg" /></a>

- [ ] Shuffle any issues being put off to future milestones
- [ ] Close all issues in current milestone (except this one)
- [ ] Spring clean
    - [ ] Re-fetch tooling
- [ ] Configure and build
- [ ] Pass all tests
    - [ ] Remote CI
    - [ ] Local
- [ ] Cut release
- [ ] Push release commit & tag to master
- [ ] Download release artifacts, GPG sign, and upload signatures
- [ ] Publish release build to [craties.io](https://crates.io/crates/sile)
- [ ] Publish rusile library to [craties.io](https://crates.io/crates/rusile)
- Update website
    - [ ] Copy and post manual, update 'latest' symlink and menu links
    - [ ] Copy changelog and prefix with a summary as a blog post
    - [ ] Tweak summary for gfm and edit into GitHub release notes
- Update downstream distro packages
    - [ ] Arch Linux: [extra/sile](https://archlinux.org/packages/extra/x86_64/sile/)
    - [ ] Homebrew: [Formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/s/sile.rb) <!-- – [pull request]() -->
    - [ ] NixOS: [nixpkgs](https://github.com/NixOS/nixpkgs/blob/master/pkgs/tools/typesetting/sile/default.nix) <!-- – [pull request]() – [tracker](https://nixpk.gs/pr-tracker.html?pr=) -->
        - [ ] Drop devel flag from any website examples that were using it
    - [ ] Ubuntu: [ppa](https://launchpad.net/~sile-typesetter/+archive/ubuntu/sile)
    - [ ] Docker Hub: [tags](https://hub.docker.com/repository/docker/siletypesetter/sile/tags)
    - [ ] GHCR: [versions](https://github.com/orgs/sile-typesetter/packages/container/sile/versions)
    - [ ] openSUSE: <!-- pinging @Pi-Cla re [specfile](https://build.opensuse.org/package/show/openSUSE%3AFactory/sile) -->
    - [ ] Fedora: <!-- pinging @hegjon re [specfile](https://src.fedoraproject.org/rpms/sile) -->
    - [ ] NetBSD: <!-- pinging @jsonn re [pkgsrc](https://pkgsrc.se/print/sile) -->
    - [ ] Void Linux: <!-- pinging @Luciogi re [template](https://github.com/void-linux/void-packages/tree/master/srcpkgs/sile) -->
    - [ ] OpenBSD: <!-- [mailing list thread](https://marc.info/?t=157907840200001) -->
- Bump downstream projects
    - [ ] [FontProof](https://github.com/sile-typesetter/fontproof) (Docker image base plus CI matrix)
    - [ ] [CaSILE](https://github.com/sile-typesetter/casile) (check, consider patch release)
- [ ] Eat cake

<!-- [This release](https://github.com/sile-typesetter/sile/releases/tag/vX.Y.Z) -->