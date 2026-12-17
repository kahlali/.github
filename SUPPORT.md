# Getting help

[繁體中文](SUPPORT.zh-TW.md)

Kahlali is a small project. This page says where each kind of message goes and what you can expect. It applies to every Kahlali repository that has no support page of its own.

## Three ways in

| You have… | Go to | Notes |
|---|---|---|
| **A bug**: something does not work as the documentation says | *Issues › New issue* in the repository the problem is in | Give the version or commit, your environment and steps to reproduce. Problems with the container image itself go to [kahlali-container](https://github.com/kahlali/kahlali-container/issues/new/choose). |
| **A question**: how to set something up, whether something is possible | [Discussions › Q&A](https://github.com/kahlali/kahlali-container/discussions/categories/q-a) | One place for questions about every Kahlali repository. Other users can answer too, and the answer stays findable for the next person. |
| **A security vulnerability** | [SECURITY.md](SECURITY.md) | Report it privately. **Do not** open a public issue or discussion. |

Ideas go to [Discussions › Ideas](https://github.com/kahlali/kahlali-container/discussions/categories/ideas) or, when you can describe the problem concretely, to an issue with the *Feature request* form.

## What to expect

- Issues and discussions are read and sorted when the maintainer can, on a best-effort basis, with no fixed schedule. There is **no guaranteed response time** and no service-level agreement for community support. Kahlali on boards is for demonstration and trial ([Main limitations](https://github.com/kahlali/kahlali-container#main-limitations)).
- We reply first to reports we can reproduce. A report without a version or steps to reproduce gets the `needs-info` label; if the information does not arrive, the issue may be closed. You can reopen it by adding the information.
- Requests outside the project's goal are closed as `out-of-scope`, with a short reason. The goal is that when managed apps on a device crash or hang, Kahlali gets them running again automatically, whether there is one or several. See [CONTRIBUTING.md](CONTRIBUTING.md#scope).
- Security reports go privately, as [SECURITY.md](SECURITY.md) describes, not through issues.

## Before you post

1. Check that you are on the latest release; older ones are not fixed (see [SECURITY.md](SECURITY.md#supported-versions)).
2. Search existing issues and discussions.
3. Note the version: the release tag or commit of the repository, and the Kahlali build you ran it on if there is one.
4. Remove passwords, private keys, tokens, IP and MAC addresses, Wi-Fi names, serial numbers and account names from anything you paste or attach.

## Commercial help

Help with a specific board, app or deployment is outside community support. See *Working with us* in [Kahlali in detail](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#working-with-us).
