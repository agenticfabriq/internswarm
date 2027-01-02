# The Board

A Board is one live graph of a product's work: features, the tasks inside
them, and the gates only a person can pass, each showing what it waits on and
what it holds up. Work starts in ordinary InternSwarm sessions, its status
comes from the work itself, and your agents keep your part of it current,
with an **Undo** on what they changed. One person can use a Board alone; a team
shares one, each person with a part of it.

The Board comes with InternSwarm 0.1.1; 0.1.0 has none.

## Turning it on

1. **Put this server on the InternSwarm relay.** The Board reaches its
   service through the relay; a machine that isn't enrolled says so and
   sends nothing. See Hosted Relay in [Operating InternSwarm](operating.md).
2. **Open the Board** from the top bar, the Board button left of Settings,
   and press **Turn on the Board**. The Board is off on each machine until
   you turn it on there.
3. **Claude Code, Codex and GitHub Copilot CLI agents get the Board's tools
   when Start agent or Restart agent launches them,** while the Board is on
   and **Agent messaging** is on in this server's settings (it is, unless
   someone turned it off). Agents already running get them when they
   restart; one without them shows **No Board tools**. A Copilot you start
   again by hand keeps them with the wrapper in
   [Multiple accounts](multi-account.md#github-copilot-cli-after-a-hand-relaunch).

## Your first Board

- **Name it.** Before your first Board, the panel asks for a **Board name**
  (one Board per product); **Create Board** makes it. Later ones come from
  **New Board**.
- **Add its repos.** Under **Repos**, **Add a repo** and pick the project on
  this server that holds it. A repo the Board already has, with no clone on
  this machine, offers **Attach a clone**.
- **Add work.** **Add work** asks what kind: a **Task** (an agent can do
  it), a **Human** task (only you can), a **Gate** (your approval), or a
  **Feature** that holds other work. Give it a title, and the feature and
  repo it belongs to. Its **Description** is optional: plain text, as many
  lines as it needs, and an agent you start on your task is given it with
  the title. Pick the work's box in the Graph to read it on its card, and
  use the card's **Edit description** to change it.
- **Say what waits on what.** In the same dialog, pick what comes **First**
  and what comes **Then**, and **Add wait**. The second now waits on the
  first. Later, pick a box in the Graph and use its card's **Waits on…**:
  it lists only what that work can wait on without making a loop.
- **Or import what you have.** The **Import** tab holds a prompt to give an
  agent in a session on one of the Board's repos. It drafts the repo's specs
  and plans as one proposal, which you review before anything is added.

## Reading it

- **Status** has five columns: **Needs you**, **Blocked**, **Ready**,
  **Running** and **Done**. Blocked work is grouped by what it waits on
  ("Waiting on Data model (3)"), and Done shows the latest few with a count
  of the rest.
- **Graph** shows each feature as a box, with lines for its waits. Open a
  feature to see the work inside it, and pick a box to see its card. The
  feature list on the left opens any feature directly; **Hide features**
  gives the graph its room.
- **Repo** narrows either view to one repo's work.
- **Each item has a number,** such as **B-12**, on its card. It never
  changes, and that Board gives it to no other item, so it is a safe way to
  name one to a teammate or an agent. Agents see it in the Board's tools and
  can use it there in place of an ID, and a notification names its item by it.
  A proposal has a number of its own, such as **P-3**; its items get theirs
  once it is accepted.
- **The search box** (⌘F while the Board is open) finds items by number or by
  words in their title or description, in any order. Status shows only what
  matches, with "1 of 3" on each column, and lists above the columns what has
  no card there: features, archived work, and whatever the **Repo** filter or,
  on a shared Board, **Show** leaves out. Graph marks what matches and fades
  the rest; Enter goes to the next match, opening the feature it is in, and
  Shift+Enter goes back. Proposals show on Status only, so Graph says how
  many of them match. Escape clears the search, and once it is empty closes
  the Board.

The Board comes back as you left it: close it to go to a terminal, open it
again, and each Board has its own view, filter, search and open item until the
app restarts. Opened over a different repo than last time, it goes to that
repo's Board. With something half written on it, or a dialog left open, it
stays where it is; going to another Board yourself drops those.

⌘⇧B opens and closes the Board, as its button in the titlebar does. ⌘P finds
it too: type "board", or a Board's name. It also finds items, by number or by
title, and opens the one you pick in **Needs you**, beside your terminal, or on
the full Board while that is open. With something half written there, a notice
offers the item instead, so finishing or leaving it stays up to you.

## Beside your terminal

The Board's button shows how many items need you, on all your Boards.
**Needs you**, the last tab of the right panel, lists them beside the
terminal: what holds up the most work first. ⌘⇧U goes to it. Where the right
panel is hidden, it opens over the terminal's right edge instead, and Escape,
a click outside it or ⌘⇧U again closes it. Your terminal never changes size
for it.

- **Open an item** to read what its agent last said about the work, and to
  answer it: **Answer**, **Approve**, **Mark done**, **Review**, or whatever its
  card asks.
  A gate shows the last word on each of the last three finished items it
  waited on. Once an item is dealt with, the next one comes up. **Next** and **Back** move
  without answering.
- **See the change** is on work an agent reported ready for review. It goes
  to the agent's session and lists, under **Source**, every file changed from
  where the task began to the commit it reported, with anything the
  agent merged in from another branch meanwhile. Click a file for its
  difference. Work held on another machine says which machine instead, and
  work whose session is no longer on this machine has no such button.
- **An item's title** opens it in the full Board's graph. With the full Board
  already open, an item you open in Needs you is picked there too; one that
  comes up by itself is not.
- **A number in the terminal is a link.** When an agent writes B-12 and its
  session's project is on a Board you see here with that item, click the
  number to open the item here. If two Boards have a B-12, a menu asks which. In a program that
  takes the mouse itself, such as a full-screen one, hold Shift as you click.
  With something half written here, the item opens once you finish it. P-3
  opens that proposal the same way. The **Path links** setting turns these
  links off with the terminal's others.
- **What the Board says about the session itself** is one press away, behind a
  mark beside the task's name in the session's header: how its automation
  stands, such as paused, and a question that needs your answer, such as a
  Start's. A question also opens by itself, over the terminal. While Needs you
  shows, both are at its top instead.

What you have half written there stays when you close the panel or look at
another tab.

## Answering your agents

What you say on an item is kept there in your words, and the agent it is for
is told.

- **An agent's question** has a box for your answer. **Answer** keeps it on the
  question, which then reads "answered by you: offset" and is done. Work that
  waited for it starts with your answer in its brief.
- **Work an agent reported ready** can be approved or sent back. **Approve**
  keeps "approved by you at abc1234" on the task. It doesn't mark it done: the
  merge does. **Send back…** asks what should change and keeps that. Either way
  the task leaves Needs you until its agent reports again. If it reported while
  you were deciding, the task stays, so you see that report too.
- **Rejecting a proposal** can say why. **Reject all from this session** takes
  one reason for all of them.
- **tell shop#1** stands beside each button, ticked, with the name of the
  session it tells: the one that asked, holds the work or made the proposal. A
  gate or your own task tells the session whose terminal you clicked its number
  in, and nobody if you came to it another way. Take the tick away to keep your
  words on the Board only. Something asked before 0.1.4, or more than 90 days
  ago, has no tick: the app has no record of which conversation asked.
- **How it arrives.** The session gets one line, such as "[iswarm] Paula
  answered B-14 on the Board: offset", the way agent mail does: after its turn
  ends, and never onto a line you have half typed there. It goes only to the
  conversation it is meant for. After a `/clear`, a resume of another
  conversation or a new agent in that terminal, it isn't sent. Codex is the one
  gap: after `/new` or `/clear` it records nothing of the new conversation
  until its first turn there, so a line sent before that turn still goes in.
- **When it could not be told,** a line above the Board's items says so by the
  item's number, and why, such as "B-14: shop#1 wasn’t told: no agent is running
  in it", with **Send** to try again while that could still work and **Dismiss**
  to put it away. With more than one Board, **Needs you** names the Board too:
  "B-14 on Launch: shop#1 wasn’t told". A line still on its way after a minute
  says what it waits for. What you said counts either way, and the agent reads
  it on the Board the next time it looks.
- **If the connection drops as you answer,** or InternSwarm quits, it doesn't
  send the answer again by itself: it looks on the Board, once it can reach it,
  for whether the answer was saved. One that is there is told to its session,
  once. One that is still not there three minutes after you sent it wasn’t
  saved, so nobody is told. The line above the Board's items says that it is
  checking, once that takes a minute, and then that your answer wasn’t saved,
  with **Copy** for your words.

What you are writing stays while you look at another item or at your terminal,
until InternSwarm restarts. On a phone, a question has **Mark done** and no box.
Your words need the relay's Board service of December 2026 or later; with an
older one the buttons are as they were.

## What your agents change

An agent with the Board's tools changes your own part of the Board itself. It
can add features, tasks, human tasks, gates and spec or plan documents, edit a
title or a description, move, archive and unarchive work, and add or remove
waits. Its changes show at once, and it tells you in a line what they were.

- **It asks you first** where a change
  - reaches into someone else's part, which they decide, or gives a part to
    someone;
  - would mark work done or not done, or archives an old plan that isn't done;
  - edits, moves or archives a task another session is working on, or any gate
    or human task, or takes one still waiting for you away with the feature
    it is in;
  - would let work past a person: some work would no longer wait on a gate or
    a human task it waited on, directly or through other work, or a feature
    would read done;
  - leaves a gate waiting on less: unfinished work it waited on, directly or
    through other work, is taken out from in front of it, so that you could
    approve the gate without seeing what is missing;
  - moves work out of a feature that is frozen, which holds automation back.

  Those wait in Needs you as a proposal. When only some of what it sent has to
  ask, the rest still goes ahead.
- **It never can** approve a gate, mark anything done, accept or reject a
  proposal, start a task, delete a Board or change who is on it.
- **See what changed, and undo it.** The last line of Needs you says how much,
  such as **agent changed 4 today**. It opens the last seven days: when, which
  session, and what, with each description as it was beside as it is. **Undo**
  puts one change back whole. If part of it has moved on, because a task it
  added has started or something was changed again, it lists what would stay
  and why, and undoes the rest only once you say so. The agent learns of it
  the next time it uses the Board.
- **It stops when you are away.** Where auto-start is on, work an agent adds
  can start by itself, and its agent can add more. After **K** automated acts
  (10 unless you change it, beside auto-start for that machine) with nothing
  from you, there or on any Board, no more start until you are back.
- **To be asked every time,** turn on **Ask me before my agents change the
  Board** in Settings, under **Board**. It holds on every machine of yours.

An item's card names the agent that touched it last, for seven days: "Changed
by your agent in shop#1, 2 h ago".

## Doing the work

- **Start** on a ready task opens a new session for it, on a fresh branch
  cut from the repo's default branch, fetched first, and hands the agent the
  task. The card follows the work from there. A GitHub Copilot CLI agent,
  started by you or by auto-start, in a worktree folder Copilot has not
  trusted first asks Copilot's folder-trust question, and waits there, its
  task not yet handed over, until a person answers it in its terminal or on
  their phone: InternSwarm cannot pass Copilot's `--trust-folder` together
  with the session's conversation ID.
- **A gate** is yours to **Approve**; **a human task** is yours to **Mark
  done**.
- **Proposals** wait in Needs you. **Review** one to accept it, rename or
  remove its items first, or reject it. One that rewrites a description shows
  the new words beside the ones there now.
- **Auto-continue (this machine)** on a task's card lets this machine keep
  an agent going on that task between its turns: a Claude Code or GitHub
  Copilot CLI agent, whose turn ends the app's Stop hook hears. A Codex
  agent's turns are not continued; its session's line says so. A Copilot
  turn that ends at a permission refused, by you or by an automation rule,
  is not continued either: Copilot runs no Stop hook after one, so an
  unattended Copilot stops there until you take it up. Nor is a Copilot turn
  a usage limit stopped, and auto-start starts no Copilot session while the
  last one its command started is stopped at a limit: until the limit's
  reset, or with none known, until a newer prompt in that session. Nor does
  it while a limit another session met on the account it would run on still
  holds ([Multiple accounts](multi-account.md#options-in-the-command) says
  how limits are kept by account). The usage
  brake, which pauses this machine's automation while an account is above
  the percent you set, covers a Copilot account by its monthly allowance,
  read on macOS only; [Multiple accounts](multi-account.md#the-board-on-several-accounts)
  says how it reads each account.

## With a team

### Joining

- **The Board owner adds you** from Members, by the email you sign in to
  the relay with. Your organisation must be on the Team plan.
- **Each of your machines then offers a join link,** "Join Tara's Board
  “Payments”", within about half a minute. Joining is your choice, made on
  each machine where you want to work on it.

### Parts

- **A part is everything under a node someone was given,** down to where a
  piece of it was given to someone else. The Board owner holds what nobody
  was given.
- **Give a part** from the node's card in the graph: Assign…, then a member
  by name, or someone else in your relay organisation by email, who is added
  to the Board first; adding someone needs the Team plan, as a Board of more
  than one person does. Reassigning says which pending proposals move to the
  new owner and which claims keep running where they are, and offers the
  deeper parts the same owner holds, unticked.
- **Its new owner is told,** not asked: its box in the graph says New, and
  its card "New, assigned by Tara", until they open it. Opening it tells Tara
  it was opened, and at which revision. They may hand it back to Tara, and to
  no one else.
- **Only a part's owner changes it directly, with two exceptions:** an owner
  above gives a part below them to someone (a card offers Assign… only to
  whoever may), and whoever owns both parents moves a node between them (its
  owner is told). Anyone else's change is proposed to the owner: work or a
  wait in their part, archiving over their unfinished work, unarchiving
  their node, a move into or out of their part. The button says to whom
  ("Propose to Tomas"). A change that reaches two owners, such as a move
  between their parts, waits until both accept; an archive over several
  owners' work shows each of them their own work inside.
- **The status view opens on your part.** "My area" shows everything under
  what you own, each owner's cards together. You act on the cards of your
  own part; the rest is there to read.

### Claims on a shared Board

- A claim held for 3 days asks its task's owner to keep it going, take it
  over, or release it if it is their own; the clock restarts at Keep going.
- A claim silent for a day asks its owner to take it over or keep waiting.
- Both leave out the times the Board service recorded itself down. A Board
  of one person has neither.

### Notifications

- **The Board tells you six things,** each one only yours: a review gate
  ready for your approval, a teammate's proposal into your part, a part given
  to you, your claim taken over, a completion or approval of yours withdrawn,
  and your automation pausing on a task. Turn any of them off in
  Settings → Notifications.
- **They come together:** what happens within two minutes arrives as one
  notice, held while you are on the Board, on every machine of yours. One
  you answered before it went out (a gate you approved, a proposal you
  decided, a part taken back) is not sent.
- **How they show** follows Notification delivery in Settings →
  Notifications: a popup and a sound where InternSwarm opens for the first
  time; where it was opened before an earlier version's choice, sound only,
  stays until you change it. Your phone gets them as push notifications,
  except one you were shown at a desktop you are at.

### When someone leaves

- **Removed by the Board owner** (Members → Remove), a person is off that
  Board only. **Taken out of the organisation,** they are off all its Boards
  within about a minute, and their machines with them; their claims lapse.
- **Their parts stay theirs,** shown "Tomas (left the team)", so nothing is
  ownerless. Whoever gave them each part is asked to give it to someone,
  or, if that person is gone too, the nearest owner above.
- **A Board owner who leaves without handing it on** leaves the Board
  going, with its owner shown as left; support hands it to a member on
  request. Hand a Board on from Members before you go.

### On a phone

The phone's Board tab lists the Board by status, Needs you first. From it
you accept or reject a proposal at the version you read, approve a gate, and
mark your own tasks done. Everything else is done on a larger screen.

### One build machine, several people

Run one InternSwarm install per person on a shared machine, never one
install for everyone. A session belongs to the person whose install runs it,
and so do its Board acts, claims and commits.

1. **Give each person their own OS user** on the machine.
2. **Install a server as that user, on two ports of its own,** since OS
   users do not separate ports. Before installing, put `ISWARM_PORT` and
   `ISWARM_HTTPS_PORT` in that user's `~/.config/iswarm/iswarm.env`: 7823
   and 8444 for the second person, 7824 and 8445 for the third, and so on,
   each one free; a port another user holds can look free, so check it as
   the install guide below says. Its HTTPS port is the one its relay tunnel
   reaches, so two installs on one port leave the second with no way in of
   its own. Each install keeps its own data under its user's home (or
   `ISWARM_DATA_DIR`, if set), never another person's. The install, and the
   check that a port is free, are in
   [Install a server with your coding agent](agent-server-install-prompt.md).
3. **Sign in and enrol each install with its person's own relay identity.**
   The Board knows each install as its own machine of that person, with its
   own device key.
4. **Log each person's agents in under their own user:** each install's
   sessions use the agent accounts in its user's home, never a shared login.
5. **Join each person's Boards on their own install,** from its join link.

Auto-start's limit of sessions at once (N) bounds each install, not the
machine: two people's installs may each run N. On a Board of more than one
person, auto-start needs the Team plan.

What to expect: each person's install is a separate machine on the Board,
so two people can each work their own tasks from the same box at the same
time.
