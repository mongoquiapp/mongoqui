<p align="center">
  <a href="https://www.mongoqui.com">
    <img src="assets/banner.png" alt="MongoQUI" width="800">
  </a>
</p>

# MongoQUI Community

MongoQUI Community is a free desktop app for MongoDB. It keeps your connections, lets you look through databases and documents, and runs `mongosh` in tabs (we call that MShell). It is the free edition of [MongoQUI](https://www.mongoqui.com).

There is no account and no sign-in. MongoQUI Community sends no telemetry of its own, and it connects only to the MongoDB servers you add. MShell is the exception to know about: it runs MongoDB's `mongosh`, which sends usage data to MongoDB by default. [MShell](#what-it-does) below says how to turn that off.

<p align="center">
  <img src="assets/screenshot.png" alt="MongoQUI Community showing the orders collection of a shop database" width="800">
</p>

This repository is where you download the app and where you tell us about bugs and missing features. The source code is not published here.

## Download

Get the latest version from the [Releases page](../../releases/latest). Each release lists the installers for it, with notes on what changed and a link to the licence terms for that release. The macOS installers are signed with our Apple Developer ID and notarised by Apple.

You also need [`mongosh`](https://www.mongodb.com/try/download/shell) 2.x for MShell. Community doesn't bundle it and uses the one you install.

## What it does

**Connections.** Save connections to standalone servers, by host and port or as a `mongodb://` string, with a user name and password if the server needs them. You can test a connection before you save it. Connection strings are kept in your operating system's keychain.

**Browsing.** A connection opens into its databases and collections. A collection shows its documents as JSON, a table or a tree, 20, 50 or 100 at a time. You filter, sort and choose fields with the syntax you would type in `mongosh`:

```js
{ status: 'active', placedAt: { $gte: ISODate('2026-01-01') } }
```

The document browser is read-only: it has no editor for adding, changing or deleting documents. A query in the browser lists up to 1,000 documents. You can copy a document as `mongosh` or Extended JSON, and see a collection's indexes and size.

**Databases and collections.** Right-click in the sidebar to create or drop a database or a collection. Dropping from the sidebar asks you to type the name first, and the sidebar won't drop MongoDB's system databases.

**MShell.** Opens `mongosh` on a connection or directly on a database. It is the real `mongosh` running in a terminal, so autocomplete, history, colours and Ctrl+C work the way they do outside the app.

MShell commands run with the permissions of the database user you connect as. They can insert, change or delete documents and drop collections, and the sidebar's name confirmation doesn't apply to them. Use a read-only database user if you only want to look.

`mongosh` sends usage data to MongoDB by default. Run `disableTelemetry()` in MShell to turn it off. MongoDB's [telemetry page](https://www.mongodb.com/docs/mongodb-shell/telemetry/) explains what it collects.

## Community and the full app

Community is small on purpose. Where it stops, it shows the name of the plan that has the feature.

| | Community | Full MongoQUI app |
| --- | --- | --- |
| Standalone servers, user name and password | Yes | All plans |
| Atlas (`mongodb+srv://`), replica sets, TLS/SSL | No | Basic and above |
| X.509, Kerberos and LDAP sign-in | No | Basic and above |
| JSON, table and tree views | Yes | All plans |
| Sort and projection | Yes | All plans |
| Index list (view only) | Yes | Basic and above |
| Create and drop databases and collections from the sidebar | Yes, type the name to drop | Basic and above |
| Open tabs | 3 | 3 on Free, 10 on Basic, 25 on Pro, unlimited on Ultimate |
| Documents per query in the browser | 1,000 | 1,000 on Free, 10,000 on Basic |
| MShell (`mongosh` in a tab) | Yes | Pro and above, desktop app |
| Visual query builder | No | Simple builder on all plans, advanced builder on Pro and above |
| Visual document editor (add, edit and delete documents) | No | Basic and above |
| Query history, saved queries and dark theme | No | Basic and above |
| Import and export, aggregation builder | No | Basic and above |
| AI query generator | No | Pro and above |

Plans change, so [mongoqui.com/pricing](https://www.mongoqui.com/pricing) is the place to check. The full app has a free plan that doesn't ask for a card: [download it](https://www.mongoqui.com/download) or get it from the [Microsoft Store](https://apps.microsoft.com/detail/9NHXTG1LLT6D).

## Report a bug or ask for a feature

Use the [issue tracker](../../issues/new/choose) for MongoQUI Community and for the full MongoQUI app, desktop or web. There are two forms:

- **Bug report**, when something doesn't work the way it should.
- **Feature request**, when the app is missing something you need. Requests for the free Community edition are especially welcome, and they help us decide what to build next.

Before you open an issue, [search the existing ones](../../issues?q=is%3Aissue). If yours is already there, add a thumbs-up or a comment with your details.

This repository is public, so please don't paste connection strings, passwords, API keys or customer data into an issue.

For your account, billing, seats or licence, write to [support@mongoqui.com](mailto:support@mongoqui.com) instead. Those need details that don't belong in a public issue.

Security problems should not go in a public issue. [SECURITY.md](SECURITY.md) explains how to report them.

## Troubleshooting

**macOS asks to allow access to the keychain.** The app keeps connection strings in the keychain, so macOS asks once before it can read them. Choose **Always Allow**. It may ask again after you install a new version.

**Linux says "Keychain is unavailable".** Install and unlock a Secret Service provider such as `gnome-keyring`.

**`mongosh` isn't found.** Apps opened from Finder or a launcher don't inherit your shell's `PATH`. The app also looks in the usual install folders. If it still can't find `mongosh`, click **Change** in the status bar and give it the path. `which mongosh` (macOS, Linux) or `where.exe mongosh` (Windows, in PowerShell or Command Prompt) will tell you what it is.

**MShell stops after the first line of multi-line input.** The prompt shows `|` and then nothing happens. This comes from `mongosh`, not from MongoQUI: we have seen it with `mongosh` 2.5.2 from Homebrew. Update `mongosh`, or install the build from [MongoDB's download page](https://www.mongodb.com/try/download/shell) and point the app at it with **Change**.

## Terms

MongoQUI Community is free to download and use, at home and at work, under the [MongoQUI Community licence terms](LICENSE.md). Each release is covered by the copy of those terms tagged with it. The full MongoQUI app has its own [Terms of Service](https://www.mongoqui.com/terms).

MongoDB is a trademark of MongoDB, Inc. MongoQUI is not affiliated with, endorsed by or sponsored by MongoDB, Inc.
