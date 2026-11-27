# imap-nv

IMAP, the Internet Message Access Protocol, is how a mail client reads a
mailbox that stays on a server: it lists folders, selects one, fetches the
headers, the structure or the body of a message, searches, flags, moves and
waits for new mail. This package is the client side of IMAP4rev2 for
novo-lang, [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051), with the
IMAP4rev1 forms a server may still speak noted where they differ.

## What it is

A mail client needs five things from an IMAP library: the bytes of a command
with the right tag, quoting and literals; a cut of the server's byte stream
into responses; those responses read into values (a folder list, the flags and
envelope of a message, the structure of its body); the rule of which command may
go in which state; and a way to wait. This package is those five, and nothing
else.

It has no socket and no TLS. A program that uses it owns the connection, runs
TLS around it ([tls-nv](https://novo-lang.org/packages/tls-nv) or `std.tls`) and
gives the package the bytes it received. The package says what to send.

**A session is a value and three calls.** `queue` takes a command and gives it a
tag, `output` answers the bytes that may go to the server now, and `feed` takes
the bytes that came back and answers the responses in them. The session tracks
the state of RFC 9051 section 3, the commands waiting for an answer, the
capabilities, and whether UTF-8 is in force for mailbox names.

**A literal is a handshake the session keeps.** A command with a literal is cut
into chunks; `output` releases the chunk after the literal when the server's `+`
has come, and `feed` counts the `+` without passing it on. A server that
announced LITERAL+ (RFC 7888) gets the whole command at once.

## Install

```
novo pkg add imap-nv
```

## Example

A client logs in, selects INBOX and fetches a message, against the dialogue of
RFC 9051 section 8. The program plays the server's side from a script; a real
program reads it from a socket.

```novo
use imapcmd
use imapresp
use imapseq
use imapsession

// Queues a command and prints what goes to the server, or why the session refuses it.
fn send(var s: imapsession.ImapSession, c: imapcmd.ImapCommand) [io]
    match imapsession.queue(var s, c)
        Ok(_)  => print(imapsession.output(var s))
        Err(m)  => println(m)

fn main() [io]
    var s = imapsession.new_session()
    imapsession.feed(var s, "* OK [CAPABILITY IMAP4rev2] IMAP4rev2 ready\r\n")

    send(var s, imapcmd.login("alice", "secret"))
    // A0001 LOGIN alice secret
    imapsession.feed(var s, "A0001 OK LOGIN completed\r\n")

    send(var s, imapcmd.select("INBOX"))
    // A0002 SELECT INBOX
    imapsession.feed(var s, "* 172 EXISTS\r\nA0002 OK [READ-WRITE] SELECT completed\r\n")

    send(var s, imapcmd.fetch(imapseq.single(12), "(UID FLAGS RFC822.SIZE)"))
    // A0003 FETCH 12 (UID FLAGS RFC822.SIZE)
    let rs = imapsession.feed(var s, "* 12 FETCH (UID 4827 FLAGS (\\Seen) RFC822.SIZE 3125)\r\nA0003 OK FETCH completed\r\n")
    match imapresp.fetch_info(rs[0])
        Some(f) => println("${f.seq} ${f.uid} ${f.size} ${f.flags[0]} in ${s.selected}")
        // 12 4827 3125 \Seen in INBOX
        None => println("not a fetch")
```

Build and test with `novo pkg build` and `novo test tests`.

## What the package contains

| Module | Contents |
| --- | --- |
| `imapwire` | The lexical layer of RFC 9051 sections 4 and 9: atoms, numbers, NIL, quoted strings, literals and lists read into a tree (`ImapVal`), and `frame_len`, which finds where a response ends counting its literals. |
| `imapresp` | `parse_response` and the typed readers: tagged and untagged responses and continuations, response codes, CAPABILITY, ENABLED, FLAGS and PERMANENTFLAGS, LIST (with the extended data of RFC 5258), STATUS, SEARCH, ESEARCH, NAMESPACE, FETCH with ENVELOPE and BODYSTRUCTURE, APPENDUID and COPYUID. |
| `imapcmd` | The commands as values and `encode`, which writes one with a tag, quoting and literals (`{n}` and the `{n+}` of LITERAL+ and LITERAL-): LOGIN, AUTHENTICATE, CAPABILITY, ENABLE, SELECT, EXAMINE, CREATE, DELETE, RENAME, SUBSCRIBE, UNSUBSCRIBE, LIST (and the extended form), NAMESPACE, STATUS, APPEND, IDLE, CLOSE, UNSELECT, EXPUNGE, SEARCH, FETCH, STORE, COPY, MOVE, the `UID` forms, NOOP, CHECK, LOGOUT. |
| `imapseq` | Sequence sets and UID sets: parse, write, membership, expansion, and a set made from numbers. |
| `imapmbox` | The mailbox name on the wire: UTF-8, or the modified UTF-7 of RFC 3501 section 5.1.3 in both directions, with the UTF-8 check. |
| `imapsession` | The client as a step: `queue`, `output`, `feed`, the states, the tags, the capabilities, literals, IDLE and the AUTHENTICATE carrier. |
| `imaphost` | A loop over a transport for a caller that wants one: `greet`, `exec`, `wait_for`, `send_raw`, generic over `ImapTransport[e]`. |

Every `pub` declaration is documented where it is declared, and
[the package's page](https://novo-lang.org/packages/imap-nv) is that reference.

## The rules a user needs

1. **A command is a value before it is bytes.** The builders in `imapcmd`
   return an `ImapCommand`; `imapsession.queue` encodes it with the session's
   idea of UTF-8 and of the literals the server takes. A string that is an
   atom goes as an atom, one that can be quoted goes quoted, any other goes as
   a literal. A mailbox name that is not valid UTF-8 is refused before a tag is
   used.
2. **A command must belong to the state.** FETCH with nothing selected, LOGIN
   twice and anything after LOGOUT are refused by `queue` with a sentence, and
   use no tag.
3. **`output` is polled.** After `queue`, and after every `feed`, ask `output`
   for the bytes to send. It answers "" when nothing may go: the chunk after a
   literal waits for the server's `+`.
4. **`feed` takes any piece of the stream.** Half a line, three lines and a
   literal that arrives in three reads are all fine; a response is answered
   when it is whole. A response that cannot be read is passed on as an
   untagged response named `PARSE-ERROR`, and the next one is read.
5. **A reader answers an option.** `list_info`, `fetch_info`, `status_info` and
   the others answer None for a response that is not the kind they read or that
   does not follow its grammar, so a client reads what it understands.
6. **A string is bytes.** A literal, a message body and a mailbox name are
   `Str`, which carries any byte; a body with 8-bit text or a NUL in it passes
   through unchanged.
7. **UTF-8 is on when the server says so.** `ENABLED UTF8=ACCEPT`, `ENABLED
   IMAP4rev2`, and a capability list with IMAP4rev2 and not IMAP4rev1 turn it
   on. Until then a mailbox name is the modified UTF-7 form, which the package
   writes and reads.
8. **AUTHENTICATE carries a mechanism and implements none.** The challenge
   comes out of `feed` as a continuation with its base64 text; the caller makes
   the answer and passes it through `auth_response`, or `auth_cancel`.
9. **IDLE is two steps.** The server's `+ idling` comes out of `feed` and sets
   `idling`; `finish_idle` is the `DONE` that ends it. No other command may be
   queued in between.
10. **A set keeps the star.** `7:*` is a range to the largest number in the
    mailbox, which only the mailbox knows; `imapseq.expand` and `contains` take
    it as an argument.

## What is not included

- **Sockets and TLS.** STARTTLS is a command the caller sends and a handshake the
  caller makes; COMPRESS=DEFLATE changes the transport the same way.
- **The SASL mechanisms.** PLAIN, SCRAM, OAUTHBEARER and the rest are the
  caller's; the package carries their bytes.
- **Message parsing.** A message body is the text of a literal. mail-nv reads it
  as a message and decodes its parts.
- **Extensions beyond the list above.** CONDSTORE and QRESYNC (RFC 7162) are
  read where a response names them (`MODSEQ`, `HIGHESTMODSEQ`) and have no
  command builders; SORT, THREAD, ID, METADATA, QUOTA, ACL, NOTIFY and BINARY
  are not here.
- **A cache or a synchronisation engine.** The package does not remember what the
  mailbox held; that is the application's.
- **SEARCH keys as values.** The criteria of SEARCH are text the caller writes,
  with `imapwire.quote` for its strings.

## Related packages

- [mail-nv](https://novo-lang.org/packages/mail-nv) reads the message a FETCH
  returns and writes the message an APPEND sends.
- [smtp-nv](https://novo-lang.org/packages/smtp-nv) sends the mail that this
  package reads.

## Tests

The suite is five files under `tests/`. What they assert comes from the RFCs
rather than from an implementation.

`tests/imapbase_tests.nv` holds the framing with literals, the grammar's values
and every fault in them, sequence sets, and mailbox names in modified UTF-7
(including the example of RFC 3501 section 5.1.3), with each way a name is
refused.

`tests/imapresp_tests.nv` holds the example responses of RFC 9051: the SELECT
data, LIST with its extended form, STATUS, the `fetch 12 full` response with
its ENVELOPE, the body structures of section 7.5.2, ESEARCH from RFC 4731,
APPENDUID and COPYUID from RFC 4315 and NAMESPACE from RFC 2342.

`tests/imapcmd_tests.nv` holds every command as the bytes it must be, including
the three forms of a string, a synchronising literal in two chunks, LITERAL+
and LITERAL-, and the APPEND of section 6.3.12.

`tests/imapsession_tests.nv` runs the dialogues: the greeting, LOGIN, SELECT,
FETCH, STORE, LOGOUT; every refusal by state; the literal handshake;
fragmented input; IDLE as in RFC 2177; AUTHENTICATE with its challenge; and
ENABLE with the change of mailbox name form.

`tests/imaphost_tests.nv` runs the loop over a tape: a transport that plays a
recorded server and logs what the client sent.

## Licence

Apache-2.0. See `LICENSE`.
