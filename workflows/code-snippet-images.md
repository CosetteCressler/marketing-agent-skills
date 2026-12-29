# On-brand code snippet images

Developer marketing runs on code samples, and code samples look best as images. I used to wait on design for every one. Now an agent makes them in about 30 seconds.

## How it works

1. **Fork ray.so.** [ray.so](https://github.com/raycast/ray-so) by Raycast is open source. My fork adds a custom theme and frame in our brand colors.
2. **Let the agent load the code.** A small script starts the local ray.so app, opens it with the brand theme selected and the snippet already pasted in, and leaves me one click from exporting.
3. **Go headless when a file is the deliverable.** For launch videos, a second script exports the PNG directly through Chrome, so code cards in videos match code images everywhere else.

## Settings I stick to

- Light theme by default, dark only when asked.
- Short snippets. Long code shrinks the font and reads badly as an image.
- The same padding and width every time, so images look like a set across channels.

## Make your own

Fork ray.so, add your theme to `app/(navigation)/(code)/store/themes.ts`, and give your agent a short skill file that tells it which theme, padding and width to use. Our branded fork stays internal, so it isn't included here.
