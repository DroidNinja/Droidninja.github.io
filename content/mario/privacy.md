---
title: "Privacy policy: Mario"
date: 2026-12-29
draft: false
description: "How the Mario app uses, stores and shares Google data."
showMetadata: false
build:
  list: never
url: "/mario/privacy/"
---

For Mario, a personal assistant app for Android made by Arun Sharma. Last updated 30 December 2026.

## Google Drive

- **What Mario can reach:** only the files it makes in the Drive of a Google account that you connect (the permission called `drive.file`). It can’t see your other files.
- **What for:** to back up what you keep in Mario’s vault, and to bring it back on a phone that doesn’t have it. Mario also reads the account’s email address, to label the backup on the phone.
- **What it saves:** a folder called “Mario vault” with a copy of each document and a list of them. The list holds each document’s name, type, kind of file, person, expiry date and groups, and a mark if an Aadhaar’s number still needs checking. It never holds the number itself. It also holds what Mario needs to put a document back together: the order of its pages, random file IDs, where the boxes that cover a number go, and whether a number was left out.
- **Where the files go:** straight from the phone to your own Google Drive. The backup doesn’t go to Mario’s server or to an AI service.
- **How documents are stored:** as normal files that aren’t locked. Anyone who can open that Google Drive can read them, including any numbers shown on the documents.
- **How passwords are stored:** if you save passwords in the vault and back them up, they go in a separate file. The phone locks that file before it leaves, with a key made from a recovery password that you choose. Mario never uploads the recovery password. Without it, nobody can open the file, including Google and Mario’s maker.

## The vault and Mario’s server

The app can be connected to a server that its owner runs. What you keep in the vault, including names and expiry dates of documents and saved passwords, isn’t sent to that server, except a document that you attach to a chat question yourself.

## Gmail and Google Calendar

Mario’s owner has also connected their own Gmail and Calendar, through a separate sign-in that only works for them. Mario reads recent emails, booking emails and calendar events to make the Today page. It can’t send, change or delete them. Details of those emails and events, including up to 1,500 characters of each recent email, are sent to Claude, an AI service from Anthropic, which chooses what to show, answers questions and writes draft replies.

When you open a boarding pass, ticket, hotel voucher or any other email in Mario, the server reads that email and its PDFs from Gmail and passes them to your phone. The server doesn’t keep a copy of what it passes on, and opening an email doesn’t send it to Claude. The phone keeps an encrypted copy, so that it opens without a connection. It deletes a booking’s email about 30 days after the booking, and any other email after about 30 days.

### Finding papers

So that you can find your papers quickly, Mario’s server also looks through the last five years of that Gmail for bills, receipts, insurance, warranties, statements, tickets and other papers. This doesn’t go to Claude.

- **What the server keeps:** each paper’s title, sender, date and file names, and the amount and the due or expiry date if the email gives them. For bills, receipts, insurance and warranties it also keeps up to 6,000 characters of the email’s text, to search in. It doesn’t open PDFs for this.
- **What it leaves out:** adverts and other emails that aren’t papers as far as it can tell, emails with sign-in codes, and card, Aadhaar and PAN numbers that it recognises. An ID, such as a passport, is listed only by its kind, sender and date.
- **When you search:** the words go to Mario’s server. The vault is searched on the phone, and nothing found there is sent.
- **What the phone keeps:** an encrypted copy of the list, without the emails’ text. When you open a paper, the server passes it on from Gmail as described above, and the phone keeps an encrypted copy for about 30 days. It keeps no copy of an ID.
- **When it goes:** a paper leaves the server’s list soon after its email is deleted from Gmail.

## Alerts and reminders

Mario can show notifications for bills, flights, papers that end, vault documents that expire, and reminders you set. The phone works these out itself from what it already has. This doesn’t go to Claude.

- **New dates:** while the app is closed, the phone asks Mario’s server for newer dates about every six hours.
- **Vault documents and reminders:** their dates stay on the phone. An alert about a vault document gives only the day it expires, not which document it is.
- **On the lock screen:** an alert can show a bill’s name, a flight or a paper’s title, but not an amount. You can hide this in Android’s notification settings.

## Chat

- **Web search:** Mario searches the web only when you turn on web search for a question or tap “Search the web”. A separate Claude then gets those words and the time in India. It isn’t given your emails, calendar, files or earlier chat.
- **Files you attach:** the whole file, including any numbers on it, goes to Mario’s server and to Claude to answer your question. The server deletes its copy before you get the answer. Anthropic keeps what Claude received for 30 days, or for five years if the owner’s Claude account allows its data to be used to improve Claude. It can’t be called back. ([Anthropic’s rules](https://code.claude.com/docs/en/data-usage)) If the file is for one of your flights or stays, the phone also keeps an encrypted copy with that booking, and deletes it about 30 days after the booking.
- **Files you add to a flight or stay:** a boarding pass or voucher that you add on the booking’s own screen stays on the phone, encrypted. It isn’t sent to the server or to Claude.
- **What Mario saves from chat:** when you attach a file or type something worth keeping, Mario saves the details on its server without asking first. These are bookings and plans (such as a flight’s number, times, seat, gate and booking reference), lasting facts in your own words, and that something is paid, done or has moved. Mario is built not to save ID, card or account numbers, or passwords. Chat shows what was saved, with an Undo button. Bookings are deleted about 30 days after they end, and changes after about 90 days. Facts stay until you delete them in Settings. Claude is given these details for your questions and the Today page.
- **What you ask Mario to remember:** it is kept on the server, word for word, and given to Claude with your questions and for the Today page, until you delete it in Settings.
- **Your questions and Mario’s answers** are kept on the server for up to 30 days, and Claude sees the recent ones. “Clear chat” in Settings deletes them from the server. Answers about files and from the web aren’t kept there.

## Checking for updates

When you tap “Check for update” in Settings, the phone fetches a small file with the latest version number from this website. GitHub hosts the website, so it sees the usual details of a web visit, such as the phone’s IP address. Mario adds only its own name, and nothing about you, your documents or your Google data.

## What Mario never does

- It doesn’t sell Google data, or use it for advertising or credit checks.
- It doesn’t use Google data to train AI models. Anthropic handles what Claude receives under [its own privacy policy](https://www.anthropic.com/legal/privacy).
- It shares Google data with nobody, apart from Claude as described above.

Mario’s use and transfer of information received from Google APIs to any other app follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Keeping and deleting data

- Backup files stay in your Drive until you delete them. When you delete a document in Mario, its Drive copy goes to the trash, which Google empties after 30 days.
- When you delete a password, the next backup leaves it out. Google Drive may keep earlier versions of the locked file for a while.
- Details read from Gmail and Calendar are kept on a server that the owner rents and runs. The app reaches it over a private network. The app also keeps an encrypted copy of recent pages on the phone, so that they open without a connection. Pages older than 30 days are removed from the phone when a newer one is saved.
- You can end Mario’s access at any time in your [Google Account](https://myaccount.google.com/connections). Files already in your Drive stay there.

## Changes and contact

If Mario starts using Google data in a new way, this page changes first. For questions, use the support address that Google shows for Mario on its sign-in screen.

[About Mario](/mario/)
