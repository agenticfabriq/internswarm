# The Board

A Board is one live graph of a product's work: features, the tasks inside
them, and the gates only a person can pass, each showing what it waits on and
what it holds up. Work starts in ordinary InternSwarm sessions, its status
comes from the work itself, and an agent proposes changes that a person
accepts. One person can use a Board alone; a team shares one, each person
with a part of it.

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
  remove its items first, or reject it. An agent with the Board's tools
  proposes its work this way.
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
