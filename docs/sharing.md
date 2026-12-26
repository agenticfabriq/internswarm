# Sharing a session

Share one session live with someone who has only a browser: no InternSwarm,
no account. They type a name and wait until you let them in, then watch the
session as it runs, read only. In one mode they can also ask you to type
something, and nothing they ask reaches the agent until you press **Send**.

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

1. In the session's header, open **Share ▾** and choose **Share this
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
wants to watch" and the session's name, with **Admit** and **Deny**; see
[The Sharing bar](#the-sharing-bar) below. On the phone, the session's view
lists it under **Waiting on you**. Nobody sees anything of the session until
you press **Admit**.

- **Up to 5 people watch at once.** A sixth Admit is refused: "5 viewers are
  watching already". At most 10 knocks wait at once; the next person is told
  "Too many people are waiting to be let in. Try again in a few minutes."
- **Let in once, in for the share's life.** In the same browser, a viewer
  who reloads the page comes straight back in. One who opens the link again
  types a name again but comes back in without your being asked, even when
  **New link** has replaced that link since.
- **Deny** turns a knock away: their page says "The host didn't let you in".
  **Remove** takes someone watching off: on a desktop it is in the Share
  pill's menu, as **Remove Tara**, and on the phone beside each person
  watching. Their page says "The host removed you from this share" and the
  view closes. Either way their asks still waiting close as declined, and
  opening the link again in that browser brings them the same answer.
- **Neither changes the link.** Anyone holding it can still knock from
  another browser, and you see a new knock. A
  [new link](#copy-link-and-new-link) stops the old one letting anyone new
  knock.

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
and presses **Ask**. You see "Tara asks to send" and, before any **Send**,
all of what they asked. Send types the text as it was asked, but for any
blank space around it, which is trimmed, from an ask and from your edit of
one alike. The three choices:

- **Send** types it into the session's agent, then Enter, as your own typing
  would.
- **Edit** opens the text for you to change, and you send your version. If
  you changed it, the viewer sees "Sent with the host's edits".
- **Decline** types nothing. The viewer sees "Declined".

Nothing reaches the agent any other way. A viewer has at most 10 asks waiting
on you at once, each 1 to 4,000 characters.

- **On a desktop,** an ask waits in the [Sharing bar](#the-sharing-bar),
  "Tara asks to send" and the session's name. One of up to 3 lines and 160
  characters shows whole there, with **Send**, **Edit…** and **Decline**.
  A longer one shows only its start, with **Show…** and **Decline**: no
  Send until you have seen it whole. **Show…** and **Edit…** open the ask
  whole in a dialog, where you can change it, with **Decline** and **Send**,
  which sends what the dialog holds, the blank space around it trimmed. An ask of more than 8 lines says its
  size, such as "32 lines · 1,204 characters".
- **On the phone,** the session's view shows the text whole, above the
  choices. An ask of more than 8 lines says its size first, and a run of
  three or more blank lines shows as one line, such as "⏎ ×30 blank lines",
  so nothing after it is out of sight. **Edit** opens the text in place, and
  **Send edited** sends your version.

**Answers to the agent's questions.** When the agent asks a numbered
question, viewers in ask-to-type mode see its options as buttons. Picking one
asks you: on a desktop, "Tara answers option 2 “Yes”", with **Send** and
**Decline**; on the phone, "Tara answers the agent's question with option 2
“Yes”". Send picks that option only while the agent is still asking that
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

## While it's shared

**On a desktop,** the session's Share button becomes a pill: a coloured dot,
then whether the session is shared or paused and how many are watching, such
as "Shared · 1 watching", "Paused · 1 watching" or "Shared · no one
watching". Only people you let in count: a knock waits in the
[Sharing bar](#the-sharing-bar). While anything waits on you there for this
session, the pill also says how much, such as "Shared · 1 watching · 1
waiting": each knock, and each ask you can answer now. The pill's tooltip,
and the top of its menu, say how it is shared and until when, such as
"Shared · ask to type · ends in 23 h". Its menu holds the share's controls:
**Copy link**, **New link**, **Pause** or **Resume**, **Stop sharing**,
**History**, and a **Remove** for each person watching, such as
**Remove Tara**.

Nothing of the share is drawn above the session's terminal, so sharing never
changes its size. A note on what an act came to shows as a notice titled
"Sharing ·" and the session's name. One that says the act went as asked,
such as "Link copied.", goes after a few seconds; one that says it didn't
stays until you dismiss it. If the app can't read the session's sharing, the
pill says "Sharing · couldn't read", and its menu still offers the controls
it knew of before, with **Try again** last.

**On the phone,** a banner shows how it is shared and until when, such as
"Shared · ask to type · ends in 23 h", and who is watching and since when,
each with **Remove**. Above it is what waits on you, and under it what your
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
session. The bar says how many wait, such as "2 waiting", or "nothing
waiting"; click it to open it. It shows while any of those servers has a
share that hasn't ended, paused ones included, so someone who never shares
never sees it.

- **A knock** has **Admit** and **Deny**; **an ask** has **Send**,
  **Edit…** and **Decline**, or **Show…** and **Decline**, as
  [Asks](#asks) says; **an answer** to the agent's question has **Send**
  and **Decline**. A held ask has none.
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
to send", with the start of what they asked).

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
**Decline** for an ask; a held ask has none.
Below it is the banner, with **Pause** or **Resume**, **Stop sharing**,
**Copy link**, **New link**, and **Remove** beside each person watching.
Sharing a session, and its History, are on a larger screen.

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
you".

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
- **The page drops the link's code from its address as soon as it opens.**
  Reloading the page before knocking needs the link again.
- **The relay carries viewers' connections and cannot read them:** their
  HTTPS ends in your server. [The relay trust model](relay-trust-model.md)
  says what the relay sees.
