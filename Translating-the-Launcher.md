This page is for translating the Linux and macOS launcher. The Windows launcher is its own implementation and isn't translated here.

We use [Weblate](https://hosted.weblate.org/projects/storyofalicia/) for translations, so all you need is a Weblate account. No Qt tools or Git needed.

## How to translate

1. Go to the [Story of Alicia project on Weblate](https://hosted.weblate.org/projects/storyofalicia/) and sign in.
2. Pick your language.
3. Translate and save. 

Your translations end up in the launcher repo as a pull request, and they'll be in the next release once it's merged.

Every string has a **context**, like *Settings* or *Game Installation & Repair*. That's the part of the launcher the string belongs to. If you want to see exactly where it's used, the source location under the string links to the code.

If you're unsure, Ask in the [Discord](https://discord.gg/storyofalicia) instead of guessing.

## Rules

- Keep placeholders like `%1` and `%2` as they are. You can move them around in the sentence, but all of them have to be there. If one is missing, the launcher just shows the English text instead.
- Keep the line breaks where they are. Weblate shows them as a symbol.
- Don't translate names like Wine, Proton, UMU, Discord or Story of Alicia.
- Try to keep it about as long as the English. Some buttons and labels don't have much space.

## Adding a new language

If your language isn't on Weblate yet, click the **Pluss** symbol to start a new translation on the project page and pick it.

It shows up in the launcher's language menu once it's merged and added to the build. The launcher shows each language in its own name, like *Nederlands* or *Norsk bokmål*.

### Regional variants

Most languages only need one translation, like `de` or `nl`. Some languages already have their own code for each written form, like Norwegian Bokmål (`nb`) and Nynorsk (`nn`), so they don't need anything extra.

If a language needs more than one variant, like Simplified and Traditional Chinese, give both a region code (`zh-cn` and `zh-tw`) instead of a plain `zh`. Otherwise they can end up with the same name in the launcher.

## Translating offline

For translating offline you can use [Qt Linguist](https://doc.qt.io/qt-6/linguist-translators.html). Download your language from Weblate under **Files -> Download translation**, translate it, and upload it again under **Files -> Upload translation**.

Qt Linguist comes with Qt, and there's also a [standalone installer for Windows](https://download.qt.io/linguist_releases/).

Please upload translation files through Weblate instead of sending them as pull requests on GitHub, so they don't conflict with translations already in progress on Weblate.