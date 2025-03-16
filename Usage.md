# Startup

Download the applicaiton, unzip the archive to a new folder that contains everything inside. To download the application, see [[How To Download|Download]].

On first startup, the application will open a webpage in your default browser to authenticate with Twitch using your account. It will do this once every few months when the login token expires.

After the twitch account is properly connected, startup is done! You can view the status of the twitch connection in the *Settings* tab. Additionally, a startup message will be sent in your Twitch chat.

# Settings

To view more details of the settings configuration, go to [[Configuration|Configuration]]

Default settings are applied automatically, and you may configure as you wish.

# Session Management

When you want to start a new session, you can go to the *Home* tab and on the left click `Open New Session`.

This will begin a queue of users who can `join` and prompt them to do so with a chat message.

You can configure the `Party Size` while the queue is open from 1-6 users.

To start a session, you click the `Start Session` button. A session will randomly grab X number of people from the queue where X is the current party size. If not enough users are in the queue, a chat message prompting more users to join will be sent and the session will *not* yet start.

When a session starts, the randomly selected users will appear in the Session Management box and appear in the Browser Source overlay. The queue will clear and the party size will lock.

Users in the party session have access to special commands, such as speaking (see [[Commands|Commands]]). The windowed box on the right will be a chatlog of these spoken TTS messages.

A session can be cancelled/ended at any time (such as during the queue phase or session phase) by pressing the *End Session* button. During which, all users will clear from the management box and overlay.

# User Management

Users join and are visible within the application only when either
1) Joining a session queue for the first time (`!join`)
2) When setting their voice to a known id via chat command

When a user is added into the application directory, you can click on them to open a configuration popup. This works both in the *Users* tab, and in the *Home* tab in the *Session Management* box.

This configuration popup lets you change the user's TTS voice *source* and voice itself. As well as let you preview the voice and save changes.

# Commands

For a complete list of commands, see [[Commands|Commands]].

Some commands are locked to only users in a session, such as speaking with a TTS voice.

Other commands are only available during specific states of the session. E.G., `join` only works when a queue is open.

# OBS & Browser Source

A browser source is accessible for use in OBS or other streaming software while the application is running.

By default, it is at `http://localhost:5000/overlay` however, you may go to the *Settings* tab to copy it directly.

In the Browser Source settings for OBS, configure the following:
 - URL: `URL for the browser source`
 - Width/Height: Whatever you want (recommend your full canvas resolution and then scale down after).
 - Control audio via OBS: Your choice. Recommend True if you want separate control in your mixer. False if you wrap all browser sources into one.
 - Custom CSS: Leave as default for background removal
 - Shutdown source when not visible: `True`
 - Refresh browser when scene becomes active: `True`

When using this browser source in OBS, you can cut off the visuals and sound of the TTS immediately by toggling *off* the visibility of the source. Do this in emergencies if you need to stop the TTS or a specific message from showing up. There is a slight delay after sending to allow you to catch up.

What will be shown is, for each user in an active session, their PFP and username. When talking via TTS, a speech bubble will appear with typing text of the message above.

# Advanced

If you want to run *debug* mode, you can run the exe from command line with parameter `--debug`