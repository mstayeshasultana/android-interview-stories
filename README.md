# Android Interview Stories

Short animated stories that turn Android concepts into pictures you can remember and explain out loud in an interview.

Each topic is a single self-contained HTML page. There is nothing to install or build: open the file in a browser.

## Topics

| Topic | Story | Folder |
|---|---|---|
| Kotlin Coroutines | A restaurant: the waiter is the main thread, the kitchen is `Dispatchers.IO` | [`coroutines/`](coroutines/index.html) |
| Kotlin Flow | A conveyor belt (cold flow) and a specials board (`StateFlow`), plus lifecycle-aware collection | [`flow/`](flow/index.html) |

More topics (Flow, Hilt, Room, WorkManager and others) will be added as I learn them while building [JobTracker](https://github.com/mstayeshasultana/JobTracker), a job application tracker for Android.

## Live version

After enabling GitHub Pages (Settings > Pages > Deploy from branch > `main` / root), the pages are at:

```
https://mstayeshasultana.github.io/android-interview-stories/
```

## Adding a topic

1. Create a new folder, for example `flow/`, with an `index.html` inside.
2. Add a card for it in the root `index.html`.
3. Add a row to the table above.
