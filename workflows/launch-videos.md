# Launch videos from a changelog entry

Every release used to need a video, and every video needed a video editor. Now an agent builds a 30 to 45 second launch video from the changelog entry, and I review it before it ships.

## How it works

1. **Start from what shipped.** The agent reads the real changelog entry, release notes or PR. It isn't allowed to invent features or version numbers.
2. **Write the story before touching video.** The agent drafts a beat sheet first: hook, the problem the update removes, what shipped, proof, and the call to action. I approve it or send it back.
3. **Build it from a scene catalog.** The video is a data file that points to pre-built, on-brand scenes (title cards, code cards, screenshots, metrics, an outro) in a [Remotion](https://www.remotion.dev/) project. The agent fills in the copy and assets; the project handles the motion and branding.
4. **Let the copy set the pacing.** Each scene gets enough time to read its words at about three words per second. If a video runs long, the fix is cutting words, never speeding up scenes.
5. **Check stills before rendering.** The agent renders a frame from the middle of every scene and looks for overflowing text or wrapped code before it renders the final MP4.

## Rules that keep it honest

- Four to eight scenes. A ninth scene is usually a sentence that should have been cut.
- No music by default.
- Every claim on screen comes from the update itself. No placeholder metrics and no invented quotes.
- Product footage comes from the real product, never a drawn UI pretending to be one.

The Remotion project itself is internal to Agno, so it isn't in this repo.
