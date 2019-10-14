1. **Make sure the [[Test Suite]] passes.** :warning:

    If the current `master` branch is not passing any of the required remote CI tests or fails locally you should not be even starting the release steps.

    At this stage you may use the `make prerelease` target at will to make sure everything runs as expected.

1. **Start clean.** :new:

    Several parts of this process don't work reliably in git repositories that have had developers mucking about in them leaving artifacts and previously built stuff around. These steps are drastic but recommended. Don't run them if you have uncommitted work in your repository!

    ```sh
    git checkout master
    git reset --hard upstream/master
    git clean -dfx
    ```

    As you go along try *not* to do any extra steps not documented here as any mucking around will almost inevitably leave things in an un-reproducable state.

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

1. **Eat cake.** :cake: