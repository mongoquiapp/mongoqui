# MongoQUI Community licence terms

Version 1.0, last updated 9 December 2026

These terms are an agreement between you and Fahid Digital Ventures LLC, a limited liability company registered in Sharjah, United Arab Emirates, trading as MongoQUI ("MongoQUI", "we", "us"). They cover MongoQUI Community, the free desktop app, and its installers and updates (the "App").

By downloading, installing or using the App you agree to these terms. If you use the App for an employer or another organisation, you agree for that organisation too, and you confirm that you are allowed to. If you do not agree, do not download, install or use the App.

## 1. What you may do

The App is free. We give you a licence to install and use it, on computers that you or your organisation own or control, for personal use and for your organisation's own work. Use at work is allowed, and there is no limit on the number of people or computers.

The licence is non-exclusive, cannot be transferred or sub-licensed, and lasts until it ends under section 9. The App is licensed to you, not sold.

## 2. What you may not do

You may not:

1. sell, rent, lease or sub-license the App, or offer it to others as a hosted or managed service;
2. redistribute the App or its installers, or publish them for download anywhere else. Share the link to the [releases page](https://github.com/mongoquiapp/mongoqui/releases) instead;
3. modify, decompile, disassemble or reverse engineer the App, or try to obtain its source code, except where the law gives you that right and it cannot be excluded by agreement;
4. remove or work around the limits that separate the App from the paid MongoQUI plans;
5. remove or change any copyright, trademark or other notice in the App;
6. use the App to break the law, or to access a database or system that you are not authorised to access.

## 3. Your data

The App runs on your computer. It needs no account, and it does not send us your connection details, your queries, your documents or usage statistics. Connection strings that you save are stored in your operating system's keychain. MShell runs `mongosh`, which sends its own usage data to MongoDB unless you turn that off (see section 4).

The App connects to the MongoDB servers that you choose. You are responsible for those servers, for the data in them, for your backups, and for having the right to access them. Dropping a database or a collection through the App cannot be undone. Commands that you run in MShell use the permissions of the database user you connect as, so they can change or delete data.

The App opens pages on mongoqui.com and github.com in your browser only when you click a link. A link to mongoqui.com adds three fixed tags to the address: that the click came from MongoQUI Community, that it came from inside the App, and which button you clicked. The App never puts your connection details, queries or documents in a link. Those sites have their own terms and privacy policies. The MongoQUI [Privacy Policy](https://www.mongoqui.com/privacy-policy) covers mongoqui.com.

## 4. Other software

The App includes open-source components. Each one stays under its own licence, and nothing in these terms limits the rights that licence gives you. The notices for those components are published with each release.

MShell runs `mongosh`, which is MongoDB's software. You install it yourself, and you use it under MongoDB's own licence and privacy terms. It collects usage data by default; running `disableTelemetry()` in MShell turns that off. MongoDB is a trademark of MongoDB, Inc. MongoQUI is not affiliated with, endorsed by or sponsored by MongoDB, Inc.

## 5. Updates and support

We may release new versions of the App, change what it does, or stop offering it. We are not obliged to do any of these.

The App comes without a support service. You can report bugs and ask for features in the [issue tracker](https://github.com/mongoquiapp/mongoqui/issues). We read what is posted there, but we do not promise a reply, a fix or a release date.

## 6. Feedback

If you send us bug reports, ideas or other feedback, we may use them in any MongoQUI product without restriction and without owing you anything. The issue tracker is public, so do not post passwords, connection strings or other confidential information there.

## 7. Ownership

MongoQUI and its licensors own the App and all rights in it, including the MongoQUI name and logo. These terms give you only the rights set out in section 1.

## 8. No warranty, and limits on our liability

The App is provided "as is" and "as available". To the fullest extent the law allows, we give no warranty of any kind, express or implied, including that the App is fit for a particular purpose, free of errors, or will run without interruption.

To the fullest extent the law allows, we are not liable for loss of data, loss of profit, loss of business, or for any indirect, special or consequential loss that arises from the App or from these terms. Because the App is free, our total liability to you for all claims is limited to USD 50.

Nothing in these terms excludes or limits liability that cannot be excluded or limited by law, or rights that you have as a consumer and that cannot be waived.

## 9. When the licence ends

You can end the licence at any time by removing the App from your computers.

The licence ends automatically if you break these terms. We may also end it by giving notice on the releases page or on mongoqui.com. When the licence ends, you must stop using the App and remove it. Sections 2, 6, 7, 8 and 11 continue to apply.

## 10. Paid plans and changes to these terms

The full MongoQUI app and its paid plans are covered by the MongoQUI [Terms of Service](https://www.mongoqui.com/terms), not by these terms.

Each release of the App has a tag, such as `v0.1.0`, and the terms that apply to a release are the copy of this file at that tag. The **Terms** link in the App and the release notes open that copy.

We may change these terms for later releases. A change never applies to a release that was published before it. If you install a later release, the terms tagged with that release apply to it.

## 11. Governing law

These terms are governed by the laws of the United Arab Emirates. The courts of Sharjah, United Arab Emirates, have exclusive jurisdiction over any dispute that arises from them, except where the law of the country you live in gives you the right to bring a claim there.

## 12. Contact

- Legal notices: [legal@mongoqui.com](mailto:legal@mongoqui.com)
- Security reports: see [SECURITY.md](SECURITY.md)
- Everything else: [support@mongoqui.com](mailto:support@mongoqui.com)
