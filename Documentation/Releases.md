# Releases

How an official release of Bosvoro Garage is made, and how anyone can check one.

## What is official

- Only releases on [github.com/JeffBSystems/bosvoro-garage](https://github.com/JeffBSystems/bosvoro-garage/releases), approved by JeffB Systems
- A release has the source code only. There is no ready-made app file. An `.ipa` that someone offers as Bosvoro Garage is not official
- Releases from V1.5.11 on also have the file `Bosvoro-Garage-V….zip`, with the source code of its tag. It is the same code as **Source code (zip)**, but GitHub counts how often it is downloaded
- Whoever builds the app signs it with their own Apple ID. That signature says who built it, not that the code is original

## Status

Checked on December 30, 2026:

- **40 releases** are published, from V1.0 up to and including V1.5.20, in the order of their versions. **V1.5.20** is marked as the latest
- **Every tag is signed** by JeffB Systems, and GitHub shows each one as **Verified**
- Each tag points to the original commit of that version. The history of the code was not changed
- **V1.5.21 to V1.5.29 do not exist as releases.** The version after V1.5.20 was called V1.5.21 while it was made, and became V1.5.30 at the request of the owner
- **V1.5.5 has no release or tag.** It was skipped on purpose; its changes are in the [changelog](../CHANGELOG.md) and in every later version
- The releases were rebuilt on December 30, 2026. The date on a release or tag can therefore be later than the date of the code; the commit shows when it was made

Many older commits have a signature with a key that GitHub does not know, so GitHub shows those commits as unverified. The signature of the tag is what counts.

A published release says which code belongs to a version. It does not say that everything was tested on an iPhone, with an adapter or in a car; [Testing](Testing.md) says what was.

## Check a release

1. Open the tag on GitHub. A signed tag shows **Verified** with the account JeffBSystems
2. Or check it yourself. GitHub lists the public signing keys of the account:

   ```sh
   git clone https://github.com/JeffBSystems/bosvoro-garage.git && cd bosvoro-garage
   curl -s https://api.github.com/users/JeffBSystems/ssh_signing_keys | grep '"key"' | sed 's/.*"key": "\(.*\)".*/release \1/' > /tmp/bosvoro-signers
   git -c gpg.ssh.allowedSignersFile=/tmp/bosvoro-signers verify-tag V1.5.20
   ```

   `Good "git" signature` means that a key of the account signed this tag. `no signature found` means that the tag is not signed
3. The release belongs to the main branch: `git merge-base --is-ancestor V1.5.20 origin/main && echo yes`
4. The credits, logos, app icon and license are complete: `git checkout V1.5.20 && Scripts/check-credits.sh && Scripts/check-brand.sh`

Step 4 alone proves little, because someone who changes the code can change these scripts too. The signature is what counts. In the app, **Settings > About** shows "Modified version" or "Unverified version" if the name or logo is not the original; without such a line nothing is promised either.

## Make a release

For the owner. A release or tag is only made after the tests and the device checks.

**Once: a key for signing**

```sh
ssh-keygen -t ed25519 -f ~/.ssh/bosvoro-signing -C "Bosvoro Garage releases"
git config gpg.format ssh
git config user.signingkey ~/.ssh/bosvoro-signing.pub
git config tag.gpgSign true
```

Choose a passphrase. Add the content of `bosvoro-signing.pub` on GitHub under **Settings > SSH and GPG keys > New SSH key**, with the type **Signing Key**. Never share the file without `.pub`, and never put it in this repository or in a cloud session.

**Each release**

Publish releases **one at a time**, in the order of their versions. Push the signed tag and check that GitHub shows it as verified **before** you publish. Finish one release completely before you start the next. Set `V` to the new version:

```sh
V=V1.5.30
git switch main && git pull --ff-only origin main
Scripts/check-credits.sh && Scripts/check-brand.sh
git tag -s "$V" -m "Bosvoro Garage $V"
git verify-tag "$V"
git push origin "$V"
```

1. Push only this tag, not `git push --tags`
2. Open the tag on GitHub and wait until it shows **Verified**. If it does not, do not publish
3. Make the release on GitHub and choose that existing tag. A tag that GitHub makes itself while you publish is not signed
4. Mark it as the latest release, and check the version, the notes and the commit

`git verify-tag` needs the file with allowed signers from [Check a release](#check-a-release), set with `git config gpg.ssh.allowedSignersFile`.

Never move, replace or delete a tag or release that is published. Something wrong? Make the next version.

## How often it is downloaded

GitHub only counts files that were added to a release, not **Source code (zip)** or a `git clone`. When a release is published, `.github/workflows/downloads.yml` therefore adds the source code as `Bosvoro-Garage-V….zip`. The app itself counts and sends nothing.

- **Everyone:** the badges at the top of the README, or `curl -s https://api.github.com/repos/JeffBSystems/bosvoro-garage/releases | grep -E '"(name|download_count)"'`
- **Owner:** clones and visitors of the last 14 days are under **Insights > Traffic**
- **A release from before this workflow:** **Actions > Countable download > Run workflow**, with its tag, such as V1.5.9.1. Counting starts at that moment

## Guard the main branch

[CODEOWNERS](../.github/CODEOWNERS) names the files for which only the owner may approve a change. GitHub only enforces that after this is set once, under **Settings > Rules > Rulesets > New branch ruleset**:

1. Target: the default branch. Enforcement: active
2. Bypass list: Repository admin, so that the owner can keep pushing directly to `main`
3. **Require a pull request before merging**, with **Require review from Code Owners**
4. **Require status checks to pass**: *Credits, logos and license* and *Tests of the credits and the brand*
5. **Block force pushes** and **Restrict deletions**

A second ruleset, for tags that match `V*`, can block changing and deleting them.
