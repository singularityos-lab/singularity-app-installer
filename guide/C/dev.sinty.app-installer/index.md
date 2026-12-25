---
title: App Installer
description: Install applications from AppImage files and Debian packages.
---

## Install a file

Open an `.AppImage` or a `.deb` from Files. App Installer reads it without running it and shows its name, version, size and SHA-256. Compare the SHA-256 with the one on the download page, then choose **Install**.

If an older version is already installed, the button says **Update**.

> Nobody has checked these files. Install them only if you trust where they came from.

## AppImage files

The application is copied to your home folder and appears in the launcher. It runs with your account and can read and change your files.

## Debian packages

The package is installed in the Linux shell and its programs appear in the launcher. They reach only the folders you share with Linux. Extra packages it needs are downloaded from Debian.

## Remove an application

Open App Installer from the launcher and choose **Remove** next to an AppImage. For a Debian package, open the same `.deb` again and choose **Remove**.
