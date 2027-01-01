# LinguaBot

LinguaBot is a Discord bot I made to help increase activity in the [Linguazad community](https://linguazad.com/). It tracks points and adds some friendly competition to make learning feel more like a game.

It has streaks for weekly tasks, sort of like Duolingo, but weekly instead of daily. I wanted people to have a reason to keep coming back without feeling like they have to show up every single day. I think a daily streak could end up being demotivating.

## Impact on community activity

I introduced the points and rewards system on October 2, 2026. After 11 weeks, I compared learner activity against the 11 weeks immediately preceding its introduction.

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Total learner messages | 71 | 125 | +76% |
| Average weekly learner messages | 6.5 | 11.4 | +76% |
| Average messages per active learner | 10.1 | 25 | +146% |
| Messages from learners active in both periods | 54 | 106 | +96% |

![VIP learner activity before and after the points system launched](docs/activity/vip-averages.png)

Three of the four returning learners increased their activity, with two more than tripling their message counts.

![Message counts before and after launch for five anonymous learners](docs/activity/learners-anonymous.png)

The comparison excludes automated messages, staff contributions and non-VIP activity. Participation varied between the two periods, so these results are encouraging but don't establish causation.

## What it does

- Awards points for writing, speaking, dictation, questions, recommendations, and task submissions.
- Tracks weekly task streaks and gives bonus points for keeping them going.
- Shows leaderboards and gives roles to the monthly winners.
- Sends points updates and reminders when a streak is about to expire.
- Lets admins adjust points and streaks, or manually award a submission.

## Screenshots

### Leaderboard

Members can see their points, weekly streaks, and where they stand.

![Leaderboard with member rankings, points, and streaks](docs/screenshots/leaderboard.png)

### Weekly task reward

Completing a task earns points and helps keep the weekly streak going. Streak bonuses increase the reward.

![Worksheet completion DM showing a two-week streak and 22 points earned](docs/screenshots/worksheet-reward.png)

### Points notifications

Members get a DM showing what they earned, their total points, and their leaderboard rank.

![Dictation and vocabulary task points notifications](docs/screenshots/points-notifications.png)

### Streak reminders

The bot sends reminders when a streak is close to expiring.

![Direct messages reminding a member to keep their streak going](docs/screenshots/streak-reminders.png)

### Monthly winners

At the end of the month, the bot announces the winners. These are the prizes we use in Linguazad.

![Monthly leaderboard and Linguazad community prizes](docs/screenshots/monthly-winners.png)

## Commands

### Member commands

| Command | What it does |
| --- | --- |
| `/my_streak` | Shows your current task streak, shield status, active week dates, and deadline countdown. |

### Admin commands

These commands require Discord Administrator permission. Members earn points through their learning activities without needing to run commands.

| Command | What it does |
| --- | --- |
| `.setserver` | Sets the current server as the bot's server. Restart afterward to sync slash commands to it. |
| `/configure` | Sets the two admins and the channels used for activities, leaderboards, and logs. |
| `/cfg` | Shows the saved server configuration. |
| `/leaderboard` | Refreshes the leaderboard. |
| `/add_points` | Adds points to a user and sends them a reward DM when the amount is positive. |
| `/remove_points` | Removes points from a user. |
| `/streak_fields` | Shows a user's current streak fields after processing elapsed periods. |
| `/set_streak_field` | Sets a streak count, anchor date, latest task date, shield balance, or processed period with validation. |
| `/set_streak` | Sets the streak count; zero clears its dates and shield. Starting an inactive streak marks today's period complete. |
| `/reset_date` | Resets a user's saved daily writing or speaking activity date. Use `/set_streak_field` for streak dates. |
| `/award_submission` | For a Forum Task outside the task forum, select `forum_task_type` too. Inside the forum, the post's tags determine the reward. Each outside message or forum thread can earn a forum reward once. |
| `/undo_submission` | Admins can paste the original message link to reverse all recorded rewards for that message, including bonuses. The bot restores affected daily dates, streaks and shields, releases the forum claim, removes reward reactions and refreshes the leaderboard. |

After a successful undo, the bot DMs the submitter with the submission link, points removed and optional `reason` (up to 1,000 characters). The reason stays out of the server log. If the DM fails, the admin receives a private warning and the undo still stands.

Undo works for automatic and manual awards recorded after the update and before the next monthly points reset. If a later submission or edit changed the same activity, the bot leaves everything unchanged. For multiple corrections to the same activity, undo the newest submission first. The original Discord message stays in place and can be awarded again.

## Running your own copy

You can run your own copy. I built it for Linguazad, so you'll need to set it up for your server, but you don't have to build everything from scratch.

### 1. Get the code

Clone this repository, open its folder, and install the dependencies:

```sh
pip install -r requirements.txt
```

### 2. Set up Discord and Firebase

Create a Discord bot in the Discord Developer Portal. Enable the Server Members, Presence, and Message Content intents. Invite it to your server with the `bot` and `applications.commands` scopes. Give it access to the channels it will use, including permission to send messages, embed links, read message history, and add reactions. For winner roles, it also needs Manage Roles, with its role above the winner roles.

Create a Firebase project, enable Firestore, and generate a service account key. Create a `.env` file in the project folder:

```dotenv
DISCORD_TOKEN=your_discord_bot_token
FIREBASE_CREDS='paste the full service account JSON here on one line'
BOT_ENV=dev
```

Replace the `FIREBASE_CREDS` placeholder with the entire service account JSON on one line. Keep your `.env` file and service account key private.

`BOT_ENV` defaults to `dev`. Set it to `prod` to use separate Firestore collections with a `prod_` prefix.

### 3. Add your server settings

In Firestore, create a document called `settings` in the `config` collection. If you're using `BOT_ENV=prod`, use `prod_config` instead.

Add these fields before starting the bot:

- `server_id`: your Discord server ID.
- `text_points_emoji`, `voice_points_emoji`, and `vip_question_emoji`: the emojis used for those rewards.
- `worksheet_points_emojis`: an array of five emojis, ordered for rewards from 20 to 28 points.
- `winner_roles`: an array of three role IDs, ordered first, second, then third.
- `task_forum_ids`: a map with `worksheet`, `reactivation`, `vocab`, `retell`, and `connect`, each containing its forum channel ID.

You can copy server, channel, and role IDs by enabling Developer Mode in Discord. The `load_config` function in `main.py` lists the settings the bot uses.

### 4. Start the bot

```sh
python main.py
```

As a server admin, use `/configure` to select the admins and channels. If you haven't set `server_id` in Firestore, use `.setserver` first and restart the bot so its commands sync to your server.

Set the optional `recommendations_channel` in `/configure` to your `recommendations` text channel (or set `recommendations_channel_id` in Firestore before starting the bot). Each post there earns 5 points and receives the existing `vip_question_emoji` reaction. The usual admin and bot exclusions apply; there is no daily limit. Admins can also select `Recommendation` in `/award_submission`.

Some messages and learning activities are specific to Linguazad. You can change those in `main.py` to fit your own community.

## Tests

After installing the dependencies, run:

```sh
python -m unittest discover -s tests -v
```

The tests use simulated Discord and Firebase services. They do not start the bot or require credentials.

Built by [Abdelrahman Ahmed](https://abdoahmed.com/).
