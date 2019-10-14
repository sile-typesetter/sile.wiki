1. **Make sure the [[Test Suite]] passes.** :warning:

    If the current `master` branch is not passing any of the required remote CI tests or fails locally you should not be even starting the release steps.

1. **Start clean.** :new:

    Several parts of this process don't work reliably in git repositories that have had developers mucking about in them leaving artifacts and previously built stuff around. These steps are drastic but recommended. Don't run them if you have uncommitted work in your repository!

    ```sh
    git checkout master
    git reset --hard upstream/master
    git clean -dfx
   ```

1. **Eat cake.** :cake: