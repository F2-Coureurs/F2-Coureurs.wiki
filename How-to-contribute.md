# How to contribute
Please first read all git related stuff in the git wiki page ([https://github.com/F2-Coureurs/F2-Coureurs/wiki/Git](https://github.com/F2-Coureurs/F2-Coureurs/wiki/Git)).


## Making changes
1. Create a feature branch in which to place your changes.
2. Make your changes to the new branch.
3. Commit the changes to the branch. Make sure that the commit message is in the correct format. See below
4. Push the branch to GitHub (Origin).
5. Open a pull request from the new branch to the original repo (Upstream)
6. Clean up after your pull request is merged.

### General remarks
* Keep your commits small

### Commit message format
````
[TASK ID] Make the example in CONTRIBUTING imperative and concrete

    Without this patch applied the example commit message in the CONTRIBUTING
    document is not a concrete example.  This is a problem because the
    contributor is left to imagine what the commit message should look like
    based on a description rather than an example.  This patch fixes the
    problem by making the example concrete and imperative.

    The first line is a real life imperative statement with a ticket number
    from our issue tracker.  The body describes the behavior without the patch,
    why this is a problem, and how the patch fixes the problem when applied.
````

**Note:** never push directly to upstream master