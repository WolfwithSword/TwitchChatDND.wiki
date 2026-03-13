# Elevenlabs

This program can integrate with Elevenlabs to provide realistic AI voices.

To use this integration, you need an account and input your API key into the settings of ChatDND.

There is a free plan available, but it is limited to 3 custom voices and 10,000 characters a month. To view other plans, check the following link:
[Elevenlabs subscription plans](https://try.elevenlabs.io/chatdnd)

Once your account is created, you can create an [API key here](https://elevenlabs.io/app/settings/api-keys).

# StreamElements

This program allows you to utilize StreamElement's same TTS Voices.

To use this integration, all you need to do is select a voice from the `streamelements` list.

For usage with the set `voice` command, use the [following list](https://github.com/WolfwithSword/TwitchChatDND/blob/main/src/tts/streamelements_tts.py#L138) as reference, but prefix the name (case-sensitive) with `se.`


# Pocket TTS

Using a local, lightweight, CPU based model to generate voices cloned from wav files, it does require downloading an external model first. Check the Configuration for Pocket-TTS for more details.