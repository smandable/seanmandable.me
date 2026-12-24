---
title: Debt Descent Privacy Policy
description: Debt Descent collects nothing. Your data stays on your device and in your own private iCloud.
---

_Last updated: December 26, 2026_

**Debt Descent does not collect any of your data, and has no servers of its own.** There are no accounts, no sign-ups, and no analytics or tracking. I can't see your data, on your device or in your iCloud.

## Where your data lives

Everything you enter is stored on your device, and (if you're signed in to iCloud) in your own private iCloud, so it stays in sync across your iPhone, iPad, and Mac. That covers your debts and the notes you keep on them, balances, APRs, payments, new charges, payment groups, planned windfalls, your incomes, your accounts, your bills, Save up goals, and your plan settings. It also covers any payment or bill you skip or defer, the balance changes the app keeps (with the interest and fees your statements charged), and the short record the app keeps when you clear older payments from History.

## iCloud sync

Sync uses Apple's CloudKit private database, a part of your personal iCloud account that only you can access. Apple encrypts it in transit and at rest, and I have no ability to read, query, or receive anything in it. Sync is automatic and free for everyone. If you've never signed in to iCloud, Debt Descent keeps everything on the device and works fully offline.

Some of your plan syncs through iCloud's key-value storage instead, which is also part of your own iCloud account. That's:

- your extra each month, any changes you've scheduled to it, and the extra your Progress tab's baseline plan uses
- your payoff method, and whether payments roll forward once a debt is paid off
- the month you want a debt gone by, if you've set one
- which paid-off debts you've already answered a payment group's question about
- your income: how much each paycheck brings, what it is before taxes if you've entered that, how often you're paid, your payday, its name if you've given it one, and the account it's deposited to
- any other incomes you've added, with the same details
- your bank balance, if you've entered one, and when you entered it
- your accounts: their names, whether each is checking, savings, or cash, their balances, the minimum you keep in each, and which account each debt, payment group, and bill is paid from (**Paid from**)
- for each account, the total that payments and bills you've since deleted or cleared had already taken out of it, so removing them doesn't put the money back
- any payment you've skipped or deferred, and the record of payments you've cleared from History
- where your plan stood at the start of each year (for the year card): your debts' balances on January 1, and the debt-free month your plan showed then

The skip, clear, and start-of-year records hold amounts, months, and dates. Those records, the target months, and the payment group answers point to a debt by an internal ID, not its name, and they hold no notes. As with the rest of your iCloud data, I can't see any of it.

If you stop syncing later, by signing out of iCloud or turning it off for this app in your device's iCloud settings, the system removes the synced copy from that device. Your data isn't lost: it stays in your own private iCloud, still unreadable to me, and reappears when you sign back in. If you want a copy that lives only on your device, use the free **Export to JSON** before signing out.

## Weekly backups

Once a week, Debt Descent saves a backup of your plan, the same file as **Export to JSON**, in its own folder in your iCloud Drive. It's stored under your Apple Account, where I can't see it, and it holds the same data iCloud sync already keeps. The app keeps the last eight. While it's on, the app also saves your plan there just before another plan replaces it, and keeps the last three of those. You can turn it off with **Weekly backup to iCloud Drive** in Settings ▸ Backups, and delete the files in Files or the Finder like any other file. **Purge All Data** deletes them too, the backups from every device. If you choose **Back up, then purge**, the backup it saves first stays.

When another plan replaces yours, the app also keeps the old one on that device for 30 days, whether or not iCloud Drive is on. Settings ▸ Backups lists each copy and can put it back. **Purge All Data** deletes the copies on the device you use it on; on your other devices they go after their 30 days.

## What moved your date

To show what moved your debt-free date, the app keeps a daily record of your plan on each device for about 13 months. It isn't synced to iCloud, and it isn't in any backup file the app makes. It starts over when another plan replaces yours, and **Purge All Data** deletes it.

## Face ID and Touch ID

If you turn on **Lock with Face ID** (or Touch ID, or Optic ID), your device's system does the check. Debt Descent never sees your face or fingerprint data, only whether the check passed.

While the lock is on, the app also keeps your debts and figures out of places outside it. Notifications leave out debt names and amounts and have no Log payment button, the widgets hide their figures, nothing from the app appears in Spotlight, Siri suggests no debts (one you name to Siri shows its kind in place of its balance), and Siri and Shortcuts actions say the app is locked before they ask for anything, and change nothing.

## Statement import & scanning

A statement you import is read on your device using Apple frameworks (PDFKit, VisionKit, Vision, and Apple Intelligence). It can be a PDF, a photo, or a paper statement scanned with the camera on iPhone and iPad. A paystub you read in **Money** is handled the same way. Camera access is used only for the statement or paystub you're scanning. The capture is processed on your device, nothing is saved until you confirm the fields it read, and the app never asks for access to your photo library. The document and its contents are never uploaded anywhere.

## Opening plan files

You can open a Debt Descent plan file (a JSON backup, or a PDF that carries a plan) with **Import plan (JSON or PDF)…** in the app. You can also open one from Files, Mail, Messages, or Finder. The file is read on your device.

- **iPhone and iPad:** the system hands Debt Descent a copy, and the app deletes that copy once it's read it.
- **Mac:** the app reads your original file and never changes it.

A PDF that doesn't carry a plan goes to the statement reader above, which also runs on your device. Nothing from the file is sent to me.

## Exports you initiate

PDF, calendar (.ics), JSON, and CSV exports, and the shareable progress, year, and paid off cards, are created on your device and saved wherever you choose (a file, a share sheet). I am not involved in and have no access to what you do with an exported file.

Some of these files hold more than they show on the page. This is what each one carries:

- **The plan PDF** always carries your whole plan inside it as an attached file, so Debt Descent can import it back. That's your debts, payments, new charges and their notes, payment groups, windfalls, extra and its scheduled changes, your incomes, your accounts (their names, kinds, and minimums, what's deposited to each and paid from each, but never their balances), bills, Save up goals, any months you've skipped or deferred, and the balance changes the app keeps, with the interest and fees your statements charged. The PDF says so on its page. Anyone you send it to can open the attachment, in Debt Descent or in a PDF reader like Adobe Acrobat.
- **The payment history PDF** lists your payments. Each time you export one, you choose **Just the payments** or **Include my plan**. It only carries your whole plan if you pick Include my plan, and then the page says so.
- **The payment history CSV** lists each payment's date, debt and its kind, amount, how much of it was extra, whether it paid a debt off or closed it into a refinance, its note, and its payment group. When you clear older payments, the option to save them as a CSV first writes the same kind of file for just those payments.
- **The month-by-month CSV and PDF** list what your plan pays each debt each month. Neither carries your plan.
- **The JSON backup** is your whole plan in one file, the same contents as the plan PDF's attachment.

## Notifications

When due-date reminders, the payday notification, the promo notification, or the statement-day balance check are on, they are scheduled as local notifications on your device. That includes the reminder that follows a skipped or deferred payment. A reminder's **Log payment** button records the payment on your device. With the lock on, a notification says what it's about without a debt's name or an amount, and has no Log payment button. No reminder data is sent anywhere.

## Widgets, Siri, and Spotlight

The widgets read a small snapshot the app saves on your device. When you log a payment from the medium widget, it leaves a small note in the same place until the app records the payment. Siri and Shortcuts actions, and your debts in Spotlight, work from the data on your device too. Debt Descent sends me nothing through any of them.

## Purchases

The optional one-time "Debt Descent Pro" upgrade is handled by Apple via the App Store. Apple processes the payment, and I never receive or store your payment information. The app only receives Apple's signed confirmation that the purchase exists, so it can unlock Pro features. If you redeem an offer code, that goes through Apple too.

## Third parties

Debt Descent includes no third-party advertising, analytics, or tracking SDKs.

## Children

Debt Descent is rated 4+ and collects no data from anyone, including children.

## Changes

If this policy ever changes, the updated version will be posted here with a new date.

## Contact

Questions about privacy? Email **[support@seanmandable.me](mailto:support@seanmandable.me)**.
