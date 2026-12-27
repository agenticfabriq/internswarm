# Sharing a session

Share one session live with someone who has only a browser: no InternSwarm,
no account. They type a name and wait until you let them in, then watch the
session as it runs, read only. In one mode they can also ask you to type
something, and nothing they ask reaches the agent until you press **Send**.

A teammate who uses InternSwarm too can be sent the share by name instead,
with no link to pass around: it appears in their app under **Shared with
me**, and they open it with no knock. See
[Sharing with a person](#sharing-with-a-person).

## What it needs

- **The session's server on the hosted relay, published through it.** A
  share's link is on the server's relay hostname, and viewers connect over
  HTTPS only. In **Server Admin**, choose **Hosted relay** as how the server
  is reached; see Hosted Relay in [Operating InternSwarm](operating.md).
- **Session sharing on for the server.** It is on unless someone turned it
  off: see [Turning sharing off](#turning-sharing-off) below.

When a session can't be shared, its **Share ▾** menu says why in place of
**Share this session…**, as "Can't share: " and one of:

- "this server isn't on the relay"
- "public access is off on this server"
- "this server isn't published through the relay"
- "sharing is off on this server"
- "this session is being deleted"

The Share button's tooltip says the same, as "Sharing isn't available: " and
the reason, and so does **Share Session…** in the session's right-click menu,
which is greyed out.

The first three are fixed in Server Admin, by publishing the server through
**Hosted relay**; the fourth by the switch in Settings. As the Share dialog
puts it: "Viewers reach a shared session through the relay: sharing works
while this server is on it, with public access and sharing on."

## Sharing a session

1. On the session's **Agent** tab, open **Share ▾** and choose **Share this
   session…**. Or right-click the session in the Navigator and choose
   **Share Session…**, which opens the session, then the same dialog.
2. Choose **Who may type**:
   - **Watch only**: "Viewers see the terminal live. Nothing they do reaches
     it."
   - **Watch and ask to type**: "Viewers can also ask you to type something.
     Nothing reaches the agent until you press Send."
3. Choose **How long**: **1 hour**, **24 hours**, or **Until I stop it**. The
   dialog starts at Watch only and 1 hour.
4. Read the warning above the buttons. It says what is shared:

   > Everything this session's Agent tab shows and has kept is shared — never
   > its other terminals — including output from before you share: up to
   > 2,000 rows of scrollback and 10,000 lines kept across screen clears, and
   > anything an agent printed, such as tokens or .env contents. Pause hides
   > the terminal only while it's on: what prints during a pause is visible
   > once you resume.

   Only the **Agent** tab is shared, whichever of the session's tabs is in
   front as you share: a Terminal tab beside it never is.

5. Press **Create link**, then **Copy**. Send the link however you like: the
   app sends it nowhere.

A session has one live share at a time. While it lasts, the Share button is
a pill whose menu holds that share's controls, not a second share (see
[While it's shared](#while-its-shared)), and the right-click menu offers
**Copy Share Link** in place of **Share Session…**.

## Letting people in

There is no passcode. Whoever opens the link is asked "What should the host
call you?", types a name of 1 to 60 characters, and presses **Ask to watch**.
Their page then says "Waiting for the host to let you in…" and goes on by
itself once you do.

On a desktop, each knock waits in the Navigator's **Sharing** bar, "Tara
(by link) wants to watch" and the session's name, with **Admit** and
**Deny**; see [The Sharing bar](#the-sharing-bar) below. On the phone, the
session's view lists it under **Waiting on you**. Nobody who opens the link
sees anything of the session until you press **Admit**. A person you share
with by name needs no Admit; see
[Sharing with a person](#sharing-with-a-person).

- **Up to 5 watch at once,** each browser let in and each machine of a
  person you shared with by name taking one place. A sixth Admit is refused:
  "5 viewers are watching already". At most 10 knocks wait at once; the next
  person is told "Too many people are waiting to be let in. Try again in a
  few minutes."
- **Let in once, in for the share's life.** In the same browser, a viewer
  who reloads the page comes straight back in. One who opens the link again
  types a name again but comes back in without your being asked, even when
  **New link** has replaced that link since.
- **Deny** turns a knock away: their page says "The host didn't let you in".
  **Remove** takes someone watching off: on a desktop it is in the Share
  pill's menu, as **Remove Tara (by link)**, and on the phone beside each
  person watching. Their page says "The host removed you from this share" and the
  view closes. Either way their asks still waiting close as declined, and
  opening the link again in that browser brings them the same answer.
- **Neither changes the link.** Anyone holding it can still knock from
  another browser, and you see a new knock. A
  [new link](#copy-link-and-new-link) stops the old one letting anyone new
  knock.

## Sharing with a person

When the person you want to show a session to uses InternSwarm too, you can
share it with them by name, on a desktop or in a browser. There is no link to
send and no knock: the share appears in their app under **Shared with me**,
and their machine proves who they are when they open it.

### What it needs

- **Each of you has verified the other's machine.** You verify the machine
  they will watch from, and they verify the machine the session runs on, in
  Settings, **Peers**, as for messages between people; see
  [Verify each other with the eight words](teammates.md#verify-each-other-with-the-eight-words).
  Only someone with a machine you have verified can be picked, and only a
  machine of theirs that you verified can open the share.
- **Your server has a relay account of its own,** as messages between people
  need, and is set up for sharing as [What it needs](#what-it-needs) says.
- **Both of you have a version of InternSwarm that shares by name.** On an
  older server the Share pill's menu has no **Share with a person…**, and an
  older app never lists the share.

### Sharing it

1. Share the session as [Sharing a session](#sharing-a-session) says. The
   mode and how long it lasts are the share's, for everyone it is shared
   with.
2. Open the Share pill's menu and choose **Share with a person…**.
3. Press **Invite** beside the person. The list holds everyone with a machine
   you verified, but you. With nobody there, it says "No one to share with
   yet: verify a teammate's machine in Peers first."

The invite goes to every machine of theirs you verified. The dialog, and the
[Sharing bar](#the-sharing-bar), list each person you invited, such as
"Paula (paula@example.com)", with each of their machines and where it
stands: **invited**, **has it** once that machine has read the share, or
**watching**. A machine you have since stopped trusting as you did when it
came in (its key changed, or is in question) reads **cut off**: it can see
nothing more of the session, and its place can go to someone else. Once it
has, the machine stays cut off even when you trust it again, until its
owner opens the share again from Shared with me.

### Who is watching, and Remove

A person who joins by name comes straight in, with nothing for you to
answer, and raises no notice. Each of their machines takes one of the 5
places a share has: Paula watching on two machines takes two. Wherever the app lists viewers, a person who joined by name reads
as the person and the machine, such as "Paula (paula@example.com) ·
device-k3f9zq", with a verified mark beside them; two of their machines are
two rows, but in the Share pill's menu, where Remove names the person once.
Someone who came by link reads with "(by link)" after the name they typed.
A name typed into the knock page can't make the mark, however it is
spelled.

**Remove acts on the person.** Remove, from the dialog's list or the
Sharing bar, from the Share pill's menu, as **Remove Paula
(paula@example.com), every machine of theirs**, or on the phone beside any
one of their machines watching, takes every machine of theirs off the share,
and none of them can come back in until you invite them again. All but the
menu's ask first: "Every machine of theirs leaves this share."; the phone's
adds that inviting them again is on a larger screen. Their row then reads **removed**, with
**Invite again**, which sends them a fresh invite and lets them back in.

Their asks work as anyone's: nothing reaches the agent until you press
**Send**.

### Shared with me

What others share with you by name is in the Navigator's **Shared with me**
bar, under **Sharing**. It says how many shares are open to you, such as "2
shared", or "nothing shared"; click it to open it. When someone shares with
you from a machine you have verified, you are also told: "Paula
(paula@example.com) shared cart-fix with you".

Each row says who shared it, the session's name and where it stands:

- **live** or **paused**, read from their machine while the bar is open.
- **needs verification**: you haven't verified their machine yet. **Verify**
  opens it in Peers; the share opens once you have.
- **no longer shared** or **you were removed**: the share ended, its session
  is gone, or they took you off it. Neither opens again.
- "this host can't let you in by name; ask them for a link": their server
  went back to a version that doesn't share by name. A link still works.
- When their machine couldn't be read, the row says why, and keeps how it
  last stood with its age, such as "live (5m ago)".

Click a row to open the session: on a desktop it opens in your browser, in a
browser layout in a new tab, already let in. If your browser won't open a
window, the row offers an **Open** link instead, for a short while. If it
says "This entry has expired", open it again from Shared with me.

**Remove** takes a row off your list. **Add a link** keeps a share link you
were sent as a row too, under its sender's name when it comes from a machine
you verified. It shows only what the link holds, "open to see", and opening
it knocks, as any link does.

## What viewers see

- **On a wider screen,** the terminal of the session's Agent tab itself,
  live and read only: nothing they type or click reaches it. They never see
  the session's other terminal tabs. Beside it are the session's status,
  the question the agent is asking, if any, and in ask-to-type mode their
  asks. **Search the session** finds text in what the terminal has kept:
  Enter finds the next match, Shift+Enter the one before. More than 12
  searches a minute from one internet address, or by one viewer from any,
  are refused: "Searching too fast — wait a moment, then search again."
  When the agent clears its scrollback while they are scrolled back, they
  see the lines kept across the clear, as you do: "Viewing frozen history —
  the agent cleared its scrollback".
- **On a phone,** the app's phone view of the session, read only, with their
  asks below it. It has no search.
- **Nothing starts for them.** Watching never starts the session's agent:
  while it isn't running, viewers see "The agent isn't running right now".
- **After 30 minutes with no mouse, touch, key or scroll,** the page stops
  showing the session: "Paused while you were away — tap to resume". A tap or
  a click brings it back.
- **Up to 3 tabs.** On a wider screen, one viewer can have the live terminal
  open in 3 tabs or windows of one browser at once. A fourth takes the place
  of the oldest, which says "Opened in another tab" and offers **Watch
  here**.
- **While you pause,** the terminal is covered: "Paused by the host. What the
  session shows is hidden until the host resumes." Search is off.
- **When the share ends,** the page says "This share has ended".

## Asks

In **Watch and ask to type**, a viewer writes in **Ask the host to send…**
and presses **Ask**. You see "Tara (by link) asks to send" and, before any
**Send**, all of what they asked. Send types the text as it was asked, but for any
blank space around it, which is trimmed, from an ask and from your edit of
one alike. The three choices:

- **Send** types it into the session's agent, then Enter, as your own typing
  would.
- **Edit** opens the text for you to change, and you send your version. If
  you changed it, the viewer sees "Sent with the host's edits".
- **Decline** types nothing. The viewer sees "Declined".

Nothing reaches the agent any other way. A viewer has at most 10 asks waiting
on you at once. An ask's text is 1 to 4,000 characters, but an ask with
[files](#files-in-an-ask) may have no text at all.

- **On a desktop,** an ask waits in the [Sharing bar](#the-sharing-bar),
  "Tara (by link) asks to send" and the session's name. One of up to 3 lines and 160
  characters shows whole there, with **Send**, **Edit…** and **Decline**.
  A longer one shows only its start, with **Show…** and **Decline**: no
  Send until you have seen it whole. **Show…** and **Edit…** open the ask
  whole in a dialog, where you can change it, with **Decline** and **Send**,
  which sends what the dialog holds, the blank space around it trimmed. An ask of more than 8 lines says its
  size, such as "32 lines · 1,204 characters". An ask with files always has
  **Show…** and **Decline** ([Files in an ask](#files-in-an-ask)).
- **On the phone,** the session's view shows the text whole, above the
  choices. An ask of more than 8 lines says its size first, and a run of
  three or more blank lines shows as one line, such as "⏎ ×30 blank lines",
  so nothing after it is out of sight. **Edit** opens the text in place, and
  **Send edited** sends your version.

**Answers to the agent's questions.** When the agent asks a numbered
question, viewers in ask-to-type mode see its options as buttons. Picking one
asks you: on a desktop, "Tara (by link) answers option 2 “Yes”", with
**Send** and **Decline**; on the phone, "Tara (by link) answers the agent's
question with option 2 “Yes”". Send picks that option only while the agent is still asking that
same question. If it has moved on, nothing is typed and you see "The
question had moved on. Nothing was typed." On the phone you can edit an
answer too, and an edit of an answer is still one choice: up to 16
characters, with no spaces.

**Invisible characters.** An ask holding an invisible or control character,
a tab included, is refused, so what you approve is what is typed. The viewer
is told "Your ask has an invisible or control character in it, such as a tab.
Take it out and ask again." Your own edit is held to the same rule.

**Held asks.** If a Send fails partway, so the app can't tell whether the
text reached the session, the ask shows "Held: it may already have been
typed, so no Send types it again while the server runs." It offers no Send or
Decline.

**Asks from a machine cut off.** An ask from a machine of someone you shared
with by name that has since been [cut off](#sharing-it) reads "(cut off)"
where the verified mark was, and says "Their machine is cut off, so this
can't be sent: it is no longer verified, or its place went to someone else."
It offers only **Decline**, and is never sent while the machine is cut off.
It keeps waiting: once that machine reads the share again, **Send** comes
back.

### Files in an ask

A viewer can attach screenshots and plain-text files to an ask. They paste a
screenshot into **Ask the host to send…**, drop files on the page, or press
**Attach** to pick them, which is the way in on a phone. Before **Ask**,
each image shows as a thumbnail and each plain-text file by its name and
size, with **×** to take it out. The text and its files come to you as one
ask, which waits for you like any other. The viewer's list of their asks
names each file and its size.

- **What can be attached:** images in PNG, JPEG, GIF or WebP, at most 8,192
  pixels wide or tall and 50 megapixels, and plain-text files: any UTF-8
  text under any name, such as a log, `.txt`, `.json`, `.csv`, `.md`,
  `.yaml` or code. An ask carries up to 5 files, at most 10 MB each and 25
  MB in all. Anything else, such as a PDF, is refused, and the viewer is
  told why: most of it at once, the rest when they press **Ask** and your
  server checks. **Attach** lets them pick any file, and the page keeps only
  images and text.
- **Kinds are checked by content, not by name.** A file is an image only
  when its bytes are a PNG, JPEG, GIF or WebP image. Anything else must be
  text, and it is shown and sent as text whatever its name: an SVG or an
  HTML page is a plain-text file, never drawn or opened. A plain-text file
  holding tag characters (U+E0000 to U+E007F), which no screen shows but an
  agent reads, is refused. The viewer's page checks first; your server
  checks again, and its check decides.
- **Limits on viewers:** each viewer can send at most 6 asks with files a
  minute. A share holds at most 50 MB of files waiting on you, and images of
  at most 100 megapixels in all. Past either, a viewer is told the host has
  too many files, or images, waiting.

**You see each file whole before Send**, and can leave any of them out.

- **On a desktop,** the ask's row in the [Sharing bar](#the-sharing-bar)
  shows each image as a thumbnail and each plain-text file by its name, size
  and first lines (up to 40, and 16 KB), with **Show…** and **Decline**.
  **Show…** opens the ask's dialog, which reads each file whole. An image
  fits the dialog's width, and is never drawn larger than it is; click it to
  see it pixel for pixel, and click again to fit it. A plain-text file is
  shown whole, in a box that scrolls. **Send** turns on once each file you
  keep has been shown.
- **On the phone,** the ask shows the thumbnails, and the first lines of
  each plain-text file. Tap an image to open it over the screen, fitted to
  its width, and tap it again for pixel for pixel. Tap **Show whole file**
  to read a plain-text file whole. **Send** waits until you have opened each
  file you keep and it has shown there.
- **Leave out** beside a file takes it out of the Send, and **Put back**
  returns it. You can send the text with no files, or files with no text.
  Editing changes the text; it never adds a file. A Send that leaves out a
  file reads to the viewer as "Sent with the host's edits", as an edit does.
- **Hidden characters show as codes.** Invisible, control and text-direction
  characters in a plain-text file are shown as their codes, such as ⟨ESC⟩,
  ⟨CR⟩ or ⟨U+202E⟩, on the row and in the whole view. A tab, a line break,
  and a CR before a line break show as themselves. Other characters show as
  they are: a no-break or wide space, or a letter from another alphabet that
  looks like a Latin one, is not marked.

**Send** copies each file you keep to where images you paste into a session
go: a folder for the session in the temporary folder of the computer the
session runs on. The copy's name keeps only letters, digits, `.`, `_` and
`-`. An image is named for its kind, such as `.png`. A plain-text file whose
name doesn't end in a plain-text ending (`.txt`, `.log`, `.md`, `.json`,
`.csv`, `.yaml`, `.yml` or `.toml`) reaches the agent with `.txt` added,
`script.py` as `script.py.txt`, its content unchanged. Send then types the
text, then each copy's path, as dropping the file into the session would.
With no text, the line starts with `Files:`.

**Where waiting files are kept.** Until you answer, an ask's files are kept
in your server's data folder, not where Send puts files for the agent.
They are deleted when you send or decline the ask, when the share ends, and
when you remove the viewer. The copies a Send made stay with your pasted
images.

**An app older than your server** can't show an ask's files, so your server
refuses its **Send** of an ask with files. Update the app to send it. An
older app can still decline it.

## While it's shared

**On a desktop,** the Share button on the session's Agent tab becomes a
pill: a coloured dot, then whether the session is shared or paused and how
many are watching, such as "Shared · 1 watching", "Paused · 1 watching" or
"Shared · no one watching". Only people watching count: those you let in, and
people you shared with by name who opened it, except a machine of theirs that
is cut off. A knock waits in the [Sharing bar](#the-sharing-bar). While
anything waits on you there for this session, the pill also says how much,
such as "Shared · 1 watching · 1 waiting": each knock, and each ask you can
answer now. In a narrow session pane it shows only what matters most, such as
"1 waiting". The pill's tooltip, and the top of its menu, say how it is shared
and until when, such as "Shared · ask to type · ends in 23 h". Its menu holds
the share's controls:
**Copy link**, **Share with a person…**, **New link**, **Pause** or
**Resume**, **Stop sharing**, **History**, and a **Remove** for each person
watching, such as **Remove Tara (by link)**, or, for a person you shared with
by name, **Remove Paula (paula@example.com), every machine of theirs**.

Nothing of the share is drawn above the session's terminal, so sharing never
changes its size. A note on what an act came to shows as a notice titled
"Sharing ·" and the session's name. One that says the act went as asked,
such as "Link copied.", goes after a few seconds; one that says it didn't
stays until you dismiss it. If the app can't read the session's sharing, the
pill says "Sharing · couldn't read", and its menu still offers the controls
it knew of before, with **Try again** last.

**On the phone,** a banner shows how it is shared and until when, such as
"Shared · ask to type · ends in 23 h", and who is watching and since when,
each with **Remove**, which asks first for a person you shared with by name,
as it removes every machine of theirs. Above it is what waits on you, and under it what your
last acts came to: a note that an act went as asked, such as "Sent Tara's
ask.", goes after a few seconds; one that says it didn't stays until you
dismiss it. If the app can't read the session's sharing, the view says so,
with **Retry**.

- **Pause** covers the terminal on every viewer's page; **Resume** shows it
  again. While paused, the pill says "Paused", and its tooltip, as the
  phone's banner does, begins "Paused · viewers see “paused by the host”".
  Viewers stay let in, and in ask-to-type mode can still ask.
- **Stop sharing** ends the share at once: "Sharing stopped. Every viewer's
  page closes."

### The Sharing bar

On a desktop, every knock and ask waiting on you is in the **Sharing** bar of
the Navigator, with **Agent traffic** and **Held mail**: across every
session you share, on every server the app is connected to, each naming its
session. Under them, each share you shared with someone by name lists those
people, with **Remove** and **Invite again**. The bar says how many wait, such as "2 waiting", or "nothing
waiting"; click it to open it. It shows while any of those servers has a
share that hasn't ended, paused ones included, so someone who never shares
never sees it.

- **A knock** has **Admit** and **Deny**; **an ask** has **Send**,
  **Edit…** and **Decline**, or **Show…** and **Decline**, as
  [Asks](#asks) says, and an ask with files always the latter; **an
  answer** to the agent's question has **Send** and **Decline**. A held ask
  has none; one from a machine cut off has only **Decline**.
- **When an act doesn't go,** its row says why until you dismiss it or close
  the bar.
- **A server you share on whose shares can't be read** (the last time they
  were read, one hadn't ended, or it has told of a knock or an ask since)
  has a row of its own, such as "Couldn't read Studio Mac's shares",
  with **Try again**. The bar never says "nothing waiting" then.

### Copy link and New link

- **Copy link**, in the Share pill's menu, copies the live share's link
  again, at any time while it lasts, as does **Copy Share Link** in the
  session's right-click menu. If the link can't be copied, it is shown for
  you to copy.
- **New link** replaces the link, and shows the new one with **Copy**: "New
  link made: the old link lets no one new in; viewers already watching
  stay." Knocks already waiting stay for you to answer. Someone opening the
  old link for the first time is told "This link was replaced". Use it when
  a link went further than you meant.

### History

**History**, in the menu of the session's Share button, shared or not, lists
every share of the session, ended ones too: when it was shared, how, how it
stands or why it ended, who came and what became of each of them, and every
ask with what became of it. The record stays until the session is deleted.

## Notices

You are told of each knock ("Tara wants to watch") and each ask ("Tara asks
to send", with the start of what they asked and any files it carries, such
as "+ 2 files"). A notice names someone only by name, with no verified mark
and no "(by link)": to tell a person who joined by name from someone who
came by link, look in the [Sharing bar](#the-sharing-bar), where the act is
answered. A person who joins by name raises no notice.

When someone shares a session with you by name from a machine you verified,
you are told so too ("Paula (paula@example.com) shared cart-fix with you");
on a desktop, opening it opens [Shared with me](#shared-with-me) at that
share.

- **On a desktop,** a notice shows in the app whichever session you are
  looking at, as Notification delivery in Settings › Notifications says. It
  stays, one per share with the newest knock or ask in it, until you open it
  or dismiss it, or until nothing waits in that share any more while its
  session is open, or, for a share still going, while the Navigator is. With
  **Desktop notifications** on, one also shows while another app is in
  front. Clicking either opens the session and the
  [Sharing bar](#the-sharing-bar), where it waits.
- **On your phone,** they come as push notifications, except one you were
  shown at a desktop you are working at. Tapping one opens the session with
  what waits on you.

## On the phone

A shared session's view on the phone shows what waits on you first, answered
there: **Admit** or **Deny** for a knock, and **Send**, **Edit** or
**Decline** for an ask; a held ask has none, and one from a machine cut off
has only **Decline**. An ask's files show in it, and its **Send** waits until
you have opened each file you keep ([Files in an ask](#files-in-an-ask)).
Below it is the banner, with **Pause** or **Resume**, **Stop sharing**,
**Copy link**, **New link**, and **Remove** beside each person watching.
Sharing a session, its History, sharing with a person and Shared with me are
on a larger screen: a phone has no Shared with me, and tapping the push of
a share sent to you by name there opens the app, not the share.

## Turning sharing off

Settings › Sharing › **Session sharing** has the server's switch, **Allow
sharing sessions on this server**. "Off ends every shared session on this
server." Press **Save sharing settings** to apply it.

With shares live, the save asks first, "End 2 shared sessions?", says
"Viewers lose access at once.", and goes ahead on **End sharing**. While the
switch is off, no session can be shared and no knock is let in.

## When a share ends

A share ends when you stop it, when its time runs out, or when its session is
deleted. Every share on the server ends when sharing is turned off, when the
server leaves the relay, or when its public access is turned off. History
says which. Asks still waiting on you close with nothing typed ("The share
ended before you answered"). The page of every viewer you let in says "This
share has ended", as does a page still waiting to be let in, except when the
session was deleted: a waiting page then says "Open the link the host sent
you". A person you shared with by name sees the share's row in their
Shared with me read "no longer shared".

## Keeping secrets safe

- **A screen can show secrets,** in what it shows now and in what it has
  kept: the warning above lists what. Share a session only once you'd show
  all of that to the people you send the link to.
- **Pause hides; it does not take back.** It covers the terminal while it is
  on. What viewers saw before stays seen, and what prints during the pause is
  visible once you resume. To end what they can see, press **Stop sharing**.
- **A link lets someone knock, not watch.** Only **Admit** shows them
  anything. A link that went further than you meant lets in no one you
  haven't admitted, and **New link** stops it letting anyone new knock.
- **A person you share with by name needs no Admit.** That is why only
  people with a machine you verified can be picked, and why their machine
  proves itself each time it opens the share: an invite that is forwarded or
  copied lets no one else in. A machine whose key changes, or comes into
  question, is cut off at once. To take someone off, **Remove** them: every
  machine of theirs goes.
- **Tell named viewers from link viewers by the mark.** Anyone with a link
  can type any name, an email included. Only a person who joined by name has
  the verified mark beside their name; one who came by link reads
  "(by link)". A machine of theirs that is cut off reads "(cut off)" in the
  mark's place, and nothing it asked can be sent.
- **A plain-text file is text the agent will read, and may act on.** An
  instruction written in one reaches the agent as if you had typed it. Read
  each one through before **Send**, and leave out any you don't want the
  agent to act on.
- **The page drops the link's code from its address as soon as it opens.**
  Reloading the page before knocking needs the link again.
- **The relay carries viewers' connections and cannot read them:** their
  HTTPS ends in your server. [The relay trust model](relay-trust-model.md)
  says what the relay sees.
