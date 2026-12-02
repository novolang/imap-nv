# Changelog

All notable changes to imap-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- Internal: `imapmbox.utf8_decode` walks the text with `utf8.decode` and `utf8.width` in place of its own decoder of 37 lines. Both refuse a truncated sequence, an overlong form, a surrogate and a value above U+10FFFF. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## 0.1.1

### Changed

- The README program calls `feed` without a binding and sends each command through a `send` function that matches the `Result` of `queue`: it prints the bytes for the server, or the message that says why the session refused the command.  No signature of the package changed.
- The manifest declares `host_only = true`: the values are strings, lists and boxed structures, so the package allocates and makes no claim for the embedded tier, so a project at the embedded tier does not hold it.  No signature of the package changed.

## 0.1.0

The first release.

### Added

- **`imapwire`**, the lexical layer of RFC 9051: `read_value` reads atoms,
  numbers, NIL, quoted strings, literals (`{n}` and `{n+}`) and parenthesised
  lists into an `ImapVal` tree, keeps the bracketed section in an item name such
  as `BODY[HEADER.FIELDS (FROM TO)]<0>`, and sets a fault flag instead of
  failing; `frame_len` finds where the first complete response in a buffer ends,
  counting its literals.
- **`imapresp`**, `parse_response` for tagged, untagged and continuation
  responses with their response codes, and typed readers for CAPABILITY,
  ENABLED, FLAGS and PERMANENTFLAGS, LIST and LSUB with the extended data of
  RFC 5258, STATUS, SEARCH, ESEARCH (RFC 4731), NAMESPACE (RFC 2342), FETCH with
  ENVELOPE, BODY and BODYSTRUCTURE (multipart, text, message/rfc822 and the
  extension data), and the APPENDUID and COPYUID codes (RFC 4315).
- **`imapcmd`**, the commands LOGIN, AUTHENTICATE, CAPABILITY, ENABLE, SELECT,
  EXAMINE, CREATE, DELETE, RENAME, SUBSCRIBE, UNSUBSCRIBE, LIST and the extended
  LIST, NAMESPACE, STATUS, APPEND, IDLE, CLOSE, UNSELECT, EXPUNGE, UID EXPUNGE,
  SEARCH, FETCH, STORE, COPY, MOVE, the `UID` forms of the last five, NOOP,
  CHECK and LOGOUT; and `encode`, which writes a command with its tag, as an
  atom, a quoted string or a literal, with `{n+}` for a server that takes it
  (LITERAL+, LITERAL- up to 4096 bytes) and a wait marked on the chunk after a
  synchronising literal.
- **`imapseq`**, sequence sets and UID sets: `parse`, `text`, `contains`,
  `expand`, `count`, `from_numbers`, with the star kept as the largest number.
- **`imapmbox`**, the mailbox name on the wire: modified UTF-7 in both
  directions (the example of RFC 3501 section 5.1.3 among its vectors), and a
  UTF-8 check that refuses overlong forms, surrogates and values above
  U+10FFFF.
- **`imapsession`**, the client as a step: `queue` gives a command a tag and
  checks it against the state of RFC 9051 section 3; `output` releases the
  chunks that may go; `feed` cuts the stream into responses, takes the greeting,
  the capabilities, the end of each command and the UTF-8 setting from them, and
  counts the continuations that release a literal. IDLE (`finish_idle`) and the
  AUTHENTICATE carrier (`auth_response`, `auth_cancel`).
- **`imaphost`**, a loop over a transport: `ImapTransport[e]`, `greet`, `exec`,
  `wait_for` and `send_raw`, which cost what the transport costs. It is named in
  `host_modules`.
- Five test suites. The vectors are the examples of RFC 9051, RFC 2177, RFC 4315,
  RFC 4731, RFC 5258, RFC 2342 and RFC 3501 section 5.1.3, byte for byte.

### Not included

- Sockets and TLS, including STARTTLS and COMPRESS as transport changes.
- The SASL mechanisms; AUTHENTICATE carries their bytes.
- Message parsing; the body of a message is the text of a literal.
- CONDSTORE and QRESYNC commands, SORT, THREAD, ID, METADATA, QUOTA, ACL, NOTIFY
  and BINARY.
- A cache or a synchronisation engine.
- SEARCH keys as values.

### Known

- A recorded session against Dovecot is not among the vectors. The dialogues
  are those of the RFCs.
- Seven `cov: skip` markers excuse the line that follows a bounded loop, which
  returns on every pass that moves, so the line cannot run.
- The mechanism-independent handling of `[CAPABILITY ...]` after LOGIN is
  `caps_stale`: when the answer carries no capability code, the session marks the
  list stale and the caller asks again.
