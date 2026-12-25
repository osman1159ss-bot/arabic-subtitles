# arabic-subtitles

Fix Arabic subtitles: punctuation, encoding and timing. **[Use it in your browser](https://osman1159ss-bot.github.io/subs/)**

<p dir="rtl">يصلح ملفات الترجمة العربية: مكان النقطة وعلامة التعجب، والترميز القديم، والتوقيت. <a href="https://osman1159ss-bot.github.io/subs/">جرّبها في المتصفح</a>.</p>

Works with .srt, .vtt, .ass and .ssa. It keeps full stops and exclamation marks on the correct side, reads old windows-1256 files, and can shift the timing. Tags, cue settings and English lines are left alone.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const Subs = require('./subs.js');

const { text } = Subs.decode(bytes);
const fixed = Subs.shift(Subs.fix(text), 1500);               // 1.5 seconds later
fs.writeFileSync('fixed.srt', Subs.toUtf8(fixed));
```

In a page, load `subs.js` with a script tag and use `window.Subs`.

## On the command line

```sh
node subs.js movie.srt > fixed.srt
node subs.js --shift 1500 movie.srt > fixed.srt
```

## Limits

- The fix is a pair of invisible Unicode marks around each Arabic line. The words themselves and the English lines stay as they are.
- There is one exception: if most of the punctuation in the file was typed at the start of the lines, we move it back to the end and tell you how many lines changed.
- If your player shows boxes, use `--marks rlm`. With it, a line that has an English word between Arabic words can still come out in the wrong order.
- If only part of a line is italic or coloured, such as an `<i>` in the middle of a sentence, some players order each part on its own and the line stays scrambled. ffmpeg does this.
- Only the old Arabic, Hebrew and Western European encodings are recognised. Old Russian or Greek files, for example, won't be read correctly.
- It needs a separate subtitle file. It can't open subtitles stored inside a video, and it can't fix disconnected letters, which come from the player or its font.

## Background

Public reports of this problem:

- https://forums.plex.tv/t/subtitle-arabic-big-problem-rtl-vs-ltr-display/599332
- https://bugs.kde.org/show_bug.cgi?id=492042

## Tests

```sh
npm test
```

## License

[MIT](LICENSE)
