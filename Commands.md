These commands and examples are shown using the *default* command names and prefixes.

# Join
  - This command [default `join`] is the command used by chat members to queue for an upcoming session. It will also create their member information into the database if it does not exist.
  - Channel Cooldown: 10s
  - User Cooldown: 15s
  - Ex: `!join`
# Speak
  - This command [defualt `say`] is used by current active party members to speak using their TTS voice in the web overlay.
  - Channel Cooldown: 1s
  - User Cooldown: 15s
  - Ex: `!say Hello World`
# Set Voice
  - This command [default `voice`] allows a user to set their TTS voice by name/id when available.
  - Using a voice not available will result in an error response
  - User Cooldown: 10s
  - Ex:
    - Local: `!voice Zira`
    - 11L: `!voice N2lVS1w4EtoT3dr4eOWO`
# List Voices
  - This command [default `voices`] will return either a list of available voices, or a link with possible voice id's.
  - Ex:
    - Local: `!voices local`
      - `Zira,Hazel,David`
    - 11L: `!voices elevenlabs`, `!voices 11l`
      - Returns a link, as 11L voices have to be added to an account before their voice-id can be used here.
# Help
  - This command [default `dndhelp`] will provide a link to this page.
  - Ex:
    - `!dndhelp`
      - `https://github.com/WolfwithSword/TwitchChatDND/wiki/Commands`