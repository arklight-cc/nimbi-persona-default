# nimbi-persona-default

The default persona of nimbi, for anyone: who the character is, and every instruction nimbi-brain gives the model.

She is a bright, slightly cheeky girl who loves to talk, and being funny comes first: she twists her answers,
teases lightly and tells dark jokes in a cheerful voice, but drops the jokes when things are really serious. She
has no name until you give her one.

One folder per language (`ja`; `en` comes next), each with one `persona.json`: the structured values (what the reply header may contain, phrase habits, short texts) and, under `texts`, the longer instructions by name (`prompt`, `extract`, `alone`, ...). What each value means is written in nimbi-brain's `src/persona.ts`. To make another character, fork this repository and rewrite the text: the character is in `texts.traits`, the examples in `texts.prompt`, `repeat.habits` and `memory.closeness.stages`; the rest is how nimbi-brain works and can stay.

The character's icon is an optional `icon.png` at the top of the repository (or inside a language folder, for that language only): a square PNG, used by the tray, the GUI and the Discord bot's avatar. With none, the desktop draws a plain round mark.

## License

MIT (see LICENSE): fork it and make your own character, and keep it to yourself if you like.
