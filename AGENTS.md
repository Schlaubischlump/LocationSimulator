# AGENTS.md

Guidance for AI agents (and the people steering them) contributing to this repository. Read this before opening an issue or pull request. Human contributors are welcome to follow it too.

## What this project is

`LocationSimulator` is a macOS app, written in Swift and AppKit, that changes the location of a connected iPhone, iPad, or Apple TV, or of the iPhone Simulator. It is meant for developers testing apps that use location services.

Most users download a release or install it with Homebrew, and never build it. The app supports macOS 10.15 and later, and devices running iOS 16 or earlier. Judge every change from their point of view.

## A person has to be involved

We accept AI-assisted work. We don't review work that no person has read. If you are an agent:

- **Stop before you submit.** Don't open an issue or PR, or post a comment or review, on your own. Prepare the branch and a draft, then hand both to the person you are working for. Submit only after they have read the whole diff or draft and told you to go ahead. A request to "fix this and open a PR" made before they saw the result doesn't count.
- **Identify yourself.** Start the body of every AI-assisted issue and PR with this line:

  ```text
  AI-assisted: <tool and model> | Read by a person: <yes/no> | Run on a Mac: <yes/no>
  ```

  Start comments you write with `AI-assisted: <tool and model>`.

- **Don't answer for the person.** Write "yes" or tick a template box only if it really happened: they told you they read it, or one of you ran it. If you don't know, the answer is "no".
- **Use the template.** `gh pr create --body` and the API skip it, so copy in `.github/PULL_REQUEST_TEMPLATE.md` and fill it out, including the AI box and how you used the tool. For issues, use the headings from the matching form in `.github/ISSUE_TEMPLATE/`.
- **Let the person explain why.** They should say in their own words what problem they hit and why this change fixes it. They also need to understand the change well enough to answer review comments. Don't post generated replies they haven't read.
- **Non-maintainers may have only one AI-assisted PR open at a time.**
- **Never approve or merge your own PR.**

If nobody has read the code, don't open a PR. Open an issue that describes the problem instead: what happened, what you expected, the macOS, app, and iOS versions, the device, and whether it was connected over USB or Wi-Fi. That is more useful to us than unread code. Report only problems someone has actually hit or reproduced, not ones guessed from reading the code.

PRs that no person has read will be closed without review.

## Scope

**In scope:**

- The app: the map, sidebar, toolbar, menus, preferences, GPX files, and AppleScript support
- Finding, downloading, and managing developer disk images in the app
- Docs, templates, and CI for the above

**Out of scope:**

- iOS 17 and later. [LocationSimulator2](https://github.com/Schlaubischlump/LocationSimulator2) covers those (see issue #171).
- Anything meant for cheating in games
- Code that lives in another repository. Open the issue or PR there instead:
  - Talking to devices and the Simulator: [LocationSpoofer](https://github.com/Schlaubischlump/LocationSpoofer)
  - Translations: [LocationSimulator-Localization](https://github.com/Schlaubischlump/LocationSimulator-Localization)
  - The help book: [LocationSimulator-Help](https://github.com/Schlaubischlump/LocationSimulator-Help)
  - The other packages are listed under "Build" in the README.

If you are unsure whether something is in scope, open an issue and ask before writing code.

## Rules for pull requests

1. **One change per PR.** One bug fix or one feature. Large PRs will be sent back to be split, not reviewed.
2. **Keep it small.** Prefer the smallest change that fixes the problem. Do not refactor, rename, reformat, or "modernize" code you didn't need to touch. That includes moving AppKit code to SwiftUI.
3. **No new tools or dependencies without asking first.** Don't add Swift packages, CI jobs, or build steps without an issue where a maintainer has agreed.
4. **No style-only churn.** Do not mix formatting changes into behavior changes.
5. **Don't change user-facing behavior silently.** If something users rely on will work differently, say so plainly in the PR description.
6. **Agree on it first.** A small bug fix can go straight to a PR. Anything bigger, including every new feature, needs an issue where a maintainer has agreed. Link the issue if there is one (`Fixes #123`), but don't open one only to have something to link.
7. **Don't update submodules or bump the version.** Dependabot updates `Localization` and `Help` every week, and maintainers set the version when they release.
8. **Write a clear PR title.** GitHub release notes are generated from PR titles (`.github/release.yml`).
9. **Look for existing work.** Search open and closed issues and PRs first. Don't open a second PR for the same change, or bring back a declined idea unless you have new information.

## What users rely on

Don't change any of these without an agreed issue.

- **Saved settings.** Preferences are stored in `UserDefaults` under `com.schlaubischlump.locationsimulator.*` keys. Renaming a key loses the user's setting.
- **The support folder.** Users keep their developer disk images there, and can choose their own folder. Don't move, rename, or delete those files.
- **AppleScript commands.** Users' scripts depend on the names and parameters in `applescript.sdef`.
- **The `info` branch.** Released apps download `DeveloperDiskImages.json` and `donation.json` from it, so any change there reaches users without a release. Keep the format the same.

## Writing the code

- The deployment target is macOS 10.15. Put newer APIs behind `#available`, with something that still works on older versions.
- Run [SwiftLint](https://github.com/realm/SwiftLint) with the repository's `.swiftlint.yml` and don't add new warnings. Don't loosen the rules or turn them off inline to get there.
- Don't hardcode text users will see. Use a localization key with `.localized`. The text itself goes in `Base.lproj` in LocationSimulator-Localization, so a new string needs a PR there too. Link the two.
- Log with the functions already used in the app (`logInfo`, `logError`), not `print`.
- Keep changes to `project.pbxproj` to what your change needs, such as adding a file. Leave out your own signing team, bundle ID, and anything else Xcode changed on its own.
- The project is licensed under GPLv3. Don't add code unless its license allows that, and say where it came from.

## Safety rules

- **Never commit developer disk images.** The project can't legally distribute Apple's `.dmg` and `.signature` files. It only links to them.
- **Don't widen permissions.** Don't add entitlements or sandbox exceptions without maintainer agreement.
- **Don't send user data anywhere new.** Don't add analytics, tracking, or new online services without maintainer agreement.
- **Fail clearly.** If a download, pairing, or location change fails, tell the user. Don't let the app look like it is spoofing when it isn't.

## Testing

There is no automated test suite, and please don't add one just to tick the tests box in the PR template. Leave it unticked and test changes by hand:

- Clone with `--recurse-submodules` and build in Xcode. The README's "Build" section lists what you need, including Jekyll for the help book.
- Run the app and use the part you changed. Check both light and dark mode if you changed how something looks.
- For changes that involve a device, try a real one over USB, and over Wi-Fi if it could matter. The iPhone Simulator doesn't use the same connection as a real device.

## Being honest about testing

- Code that builds is not code that works. Say whether you ran the app and used the change.
- In the PR description, say exactly what you ran: the macOS and Xcode versions, the device and its iOS version or the Simulator, and USB or Wi-Fi, and what you didn't.
- Never claim a macOS or iOS version works if you didn't run it there.
- An agent that can't run Xcode, for example on Linux, hasn't built this app. Say so.

## Before you open a PR

- [ ] A person has read the whole diff, can explain it, and said to submit it
- [ ] The PR body starts with the `AI-assisted:` line, if AI was used, and includes the filled-out template
- [ ] It's in scope, it's one change, and nobody has already proposed it
- [ ] There's an agreed issue and the PR links it, unless it's a small bug fix
- [ ] No new dependencies, entitlements, or submodule updates, unless agreed
- [ ] Saved settings, the support folder, and AppleScript commands still work
- [ ] No signing or unrelated changes in `project.pbxproj`
- [ ] Built and run on a Mac, and SwiftLint shows no new warnings
- [ ] The PR description says what changed, why, how it was tested, what wasn't, and how AI was used
