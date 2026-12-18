# JSON Embed Syntax
Lemonbot has a custom function called "json_to_embed" that converts JSON files to Discord embeds. Use this template to create embeds with `/embed`.
```JSON
[
  {
    "title": "Example Embed #1",
    "url": "https://example.com",
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
    "color": "#FFFF00",
    "author": { "name": "Lorem ipsum", "url": "https://picsum.photos/1920/1080", "iconURL": "https://picsum.photos/1920/1080" },
    "thumbnail": "https://picsum.photos/1920/1080",
    "image": "https://picsum.photos/1920/1080",
    "fields": [
      {"name": "Normal field", "value": "Lorem ipsum dolor sit amet"},
      {"name": "Inline field #1", "value": "Lorem ipsum dolor sit amet", "inline": true},
      {"name": "Inline field #2", "value": "Lorem ipsum dolor sit amet", "inline": true}
    ],
    "footer": { "text": "Lorem ipsum", "iconURL": "https://picsum.photos/1920/1080" },
    "timestamp": "2026-12-13T14:33:00-06:00"
  },
  {
    "title": "Example Embed #2",
    "description": "You can have up to 10 embeds. All fields are optional."
  }
]
```
Result:\
<img width="506" height="665" alt="sent embed" src="https://github.com/user-attachments/assets/39a377c9-1a5a-41bc-bd6c-8fa4e6a647f4" />
