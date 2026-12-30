# Otis Tells

Short, eerie "In this town" stories for vertical videos, from the first idea to the finished blocky 3D film.

You need an **Otis Tells account**. It comes with Story Town Kit, a folder of 3D tools from [otistells.com](https://otistells.com) that you pay for once. Log in, and Claude writes the story with you, checks it to the second, and builds the town, the people, the captions and the sound on your own computer with Blender. No video AI is used.

## Add it
In Claude Code (2.1.275 or newer):

```
/plugin install otis-tells --marketplace otistells/otis-tells
```

Then type `/mcp`, choose **otis-tells**, log in, and say yes on our page.

## Try it
- "Plan a 60 second story about a town where nobody may whistle after dark."
- "Here is my script. Where are the plot holes?"
- "Make the video of this story with my Story Town Kit."
- "The hat is floating at 0:23. Fix that scene."

## What is inside
- `skills/otis-tells`: how to write the story and build the video with the kit you downloaded.
- `.mcp.json`: the connection to `https://otistells.com/mcp`. After you log in it finds town rules, plans a story, checks a script, opens your lessons, and says whether your account is active.

No hooks, and nothing is downloaded by itself.

## What it sends
The rule or script you want checked. We answer and keep no copy. [Privacy](https://otistells.com/privacy)

## What the video needs
Windows, or a Mac with an Apple chip, 8 GB of memory, about 5 GB free.

## Help
hello@otistells.com

Made by Otis Tells. The files here are under the MIT licence. Story Town Kit has its own licence. Not affiliated with Anthropic, OpenAI or Blender.
