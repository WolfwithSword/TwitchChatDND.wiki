# Twitch Bot

Most if not all settings for the Twitch bot will update immediately when you click save, including any active commands. If they do not, a restart of the program will resolve any issues.

## Channel

Your channel name that will run the chat bot and request authorization from. This is autopupulated once you have authorized the app to use your login.

## Command Prefix

Choose between `!, ~, +, &` as command prefixes.

## Commands
See [[Commands|Commands]] for more information

    - Join
    - Speak
    - Set Voice
    - List Voices
    - Help

The `help` command and __all cooldowns__ are currently only configurable in the `config.ini` generated after first launch. To configure these settings not available in the UI, please do so when the application is *not* running.

# Browser Source

Under browser source, you can copy the current URL for the browser source to use in OBS. [default `http://localhost:5000/overlay`]

Additionally, you can set the current port of the local webserver [default `5000`]. If you change this port, please restart the application to ensure everything works as expected.

# ElevenLabs TTS

## API Key

Your Elevenlabs API key from your account. See [[Elevenlabs Integration|Integrations#Elevenlabs]] for more details.

## Warning Limit

The number of credits remaining which if you get below, the program will warn you about.

## ElevenLabs Added Voices

The list of all currently added 11L voices. You can click on one to select it to either *remove* or *preview*.

## Buttons

### Import All
Import all of your 11L voices from your account at once.
### Add Voice
Add a specific 11L voice (from your account) to the list of added voices. Requires its voice-id.
### Remove Voice
Remove the currently selected voice. All members with that voice set as their TTS voice will be reset to a Local TTS voice.
### Preview Voice
When a voice is selected, clicking this will play a preview voice clip of the voice.

Previewing a voice will do a one-time fetch using credits, but will cache voices for a few months if you wish to preview a specific voice again.
