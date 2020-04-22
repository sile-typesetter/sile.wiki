1. **Make sure the [[Test Suite]] passes.** :warning:

    If the current `master` branch is not passing any of the required remote CI tests or fails locally you should not be even starting the release steps.

    At this stage you are encouraged to use the `make prerelease` target at will to make sure _everything_ runs as expected.

1. **Start clean.** :new:

    Several parts of this process don't work reliably in git repositories that have had developers mucking about in them leaving artifacts and previously built stuff around. These steps are drastic but recommended. Don't run them if you have uncommitted work in your repository!

    ```sh
    git checkout master
    git reset --hard upstream/master
    git clean -dfx
    ```

    As you go along try *not* to do any extra steps not documented here as any mucking around will almost inevitably leave artifacts and other things in an state that is not reproducible.

1. **Fetch the tooling used for cutting releases.** :wrench:

    Don't tell me you have this stuff already because you just nuked it in the previous step (you did start clean, didn't you). You need this Javascript baggage to generate the ChangeLog and other stuff that will happen automatically while making the release. No you may not fake it by hand.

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

1. **Make source distribution(s).** :rooster:

    ```sh
    make dist
    ```

1. **Upload artifacts.** :arrow_up:

    Temporarily disable "include administrators" in master branch [protection](https://github.com/sile-typesetter/sile/settings/branch_protection_rules/15545464)

    ```sh
    # Pushes both branch and tags at once
    git push upstream --tags :
    ```

    Manually open a release matching the tag, and attach:

        * The `sile-$(VERSION).tar.bz2` file from the previous step, and
        * The `sile-$(VERSION).pdf` manual also as built in the previous step.

    *Note we _should_ set this step up to happen form CI on pushing tags...*, see #759.

1. **Update website.** :newspaper:

    * [ ] Copy PDF manual to [website repository](https://github.com/sile-typesetter/sile-typesetter.github.io), symlink to latest, update link in menu, commit, push.
    * [ ] Copy changelog and massage the significant bits into a blog post about the release.

1. **Update any distros we can.** :hammer:

    * [ ] Submit Arch Linux out-of-date flag on [sile package](https://aur.archlinux.org/packages/sile) (@alerque can update).
    * [ ] Submit update to [Void Linux package](https://github.com/void-linux/void-packages/tree/master/srcpkgs/sile).
    * [ ] Submit update to [Homebrew formula](https://github.com/Homebrew/homebrew-core/blob/master/Formula/sile.rb).
    * [ ] Submit update to [NixOS package](https://github.com/NixOS/nixpkgs/blob/69d58ee24506e2b3b5aff347ae3b0791110340ec/pkgs/tools/typesetting/sile/default.nix).
    * [ ] Ping other distro managers ([repology](https://repology.org/project/sile/versions)).

1. **Let the world know.** :loudspeaker:

    Twitter, etc.

1. **Pave the way for the next release.** :checkered_flag:

    * Review [milestones](https://github.com/sile-typesetter/sile/milestones?direction=asc&sort=title&state=open), move any postponed issues to next release, close current release, rename next `*.x` milestone to next version number, add new `*.x` milestone for non-planned issues.

1. **Eat cake.** :cake:

----

See full [release checklist](https://github.com/sile-typesetter/sile/wiki/Release-Checklist) for howto, this is just a checklist version:

- [ ] Pass all tests
- [ ] Spring clean
- [ ] Re-fetch tooling
- [ ] Configure
- [ ] Cut release
- [ ] Make source
- Upload artifacts
    - [ ] Push tag to master
    - [ ] Open Github release on tag
    - [ ] Attach tar.bz2
    - [ ] Attach manual (renamed with version number)
- Update website
    - [ ] Write summary version of changelog as blog post
    - [ ] Copy and post manual, update latest and menu links
    - [ ] Tweak summary and edit into Github release notes
- Update distro packages
    - [ ] Arch Linux
    - [ ] Void Linux: [Pull Request](https://github.com/void-linux/void-packages/pull/18306)
    - [ ] NixOS: [Pull Request]()
    - [ ] Homebrew: [Pull Request](https://github.com/Homebrew/homebrew-core/pull/53500)
    - [ ] BSD Ports: [mailing list thread](https://marc.info/?t=157907840200001)
    - [ ] Ubuntu: [ppa](https://launchpad.net/~sile-typesetter/+archive/ubuntu/sile)
    - [ ] Docker
- [ ] Shuffle milestones
- [ ] Eat cake