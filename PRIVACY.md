# Roh (روح) — Privacy Policy

_Last updated: 2026-07-20_

Roh is a private messenger built to keep as little data as possible off your device.

## What we collect

- **Username and password.** You choose a username and password when you sign up.
  No phone number, no email address, and no other personal identifier is
  requested or required. Your password is hashed on your device before it is
  ever sent, and the server stores only a salted hash — never your raw password.
- **Messages.** All messages are end-to-end encrypted on your device before
  they leave it (X25519 key exchange + XSalsa20-Poly1305 encryption). The relay
  server that delivers messages between you and your contacts only ever sees
  encrypted ciphertext and routing information (which username a message is
  for) — it cannot read message content. Messages are stored locally on your
  device only; the relay does not retain delivered messages.
- **Push notification token.** If you enable notifications, your device's FCM
  (Firebase Cloud Messaging) push token is used solely to alert you that a new
  message has arrived so the app can wake up and fetch it. The notification
  itself never contains message content ("New message from X — open Roh to read").
- **Imported chat history (optional).** If you choose to import a WhatsApp
  export file, it is read and processed entirely on your device. It is never
  uploaded anywhere.

## What we don't do

- No analytics or tracking of any kind.
- No advertising or ad networks.
- No selling or sharing of data with third parties beyond the push-notification
  delivery described above (which uses Google's Firebase Cloud Messaging
  infrastructure to deliver the notification itself, not message content).
- No access to your contacts, camera, microphone, or location.

## Data storage

Your messages and chat history are stored only in a local database on your
device. The relay server keeps no message history — it forwards messages in
real time, or briefly queues them (undelivered messages only, for a limited
time) if you're offline, then discards them once delivered.

## Your control

Since there's no phone number or email tied to your account, you are the only
one who can access it — but that also means there is no password-recovery
mechanism. If you lose your password, that username cannot be recovered.

## Contact

Questions about this policy: nadertahan86@gmail.com
