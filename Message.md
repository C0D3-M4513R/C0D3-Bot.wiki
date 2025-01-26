Welcome to the C0D3-Bot wiki!


## Available components of the `/message` data:
- "flags" - See below
- "content" - This is just a string and denotes what the message should say.  
- "components" - An array of Arrays of [Buttons](https://discord.com/developers/docs/interactions/message-components#button-object-button-styles). The first, outer Array denotes the Row. The inner Array denotes the position of the Button inside the row. A max of 5 rows and a max of 5 buttons per row is allowed. That is a Discord limitation!
- "replace_embeds" - An array of [Embeds](https://discord.com/developers/docs/resources/channel#embed-object). Will replace existing embeds when the `flags` specify to edit a new message. Otherwise will just be added like `add_embeds`.
- "add_embeds" - An array of [Embeds](https://discord.com/developers/docs/resources/channel#embed-object). These embeds will always be appended to existing embeds. These embeds will go after `replace_embeds`.


## Flags:
- `"flags": "NoReply"` - Causes the bot to send a separate new message, so that the little reply to `User used message` is hidden. The bot has to have "Send Message" permissions in that channel, or errors will occur.
- `"flags": "Ephemral"` - Makes the response only visible to the person running the command.
- `"flags": "Reply"` - The default. Basically the same as `Ephemral`, but visible to everyone.
- `"flags": {"NoCommandReply":{id: messageid}}` - Causes the bot to send a new message (like with `"flags": "NoReply"`), but replies to the messageid in the same channel
- `"flags": {"Edit": {"id": messageId}}` - Causes the Bot to edit a previously sent message from the bot. This is useful in conjunction with `NoReply`

## Gui editors?

A good place to have a nice gui editor of components and embeds is https://message.style/app/editor.
After editing your components and embeds, just go to the json code.
Then you can copy&past the components array (assuming you only added buttons) and the embed array.
You might need to remove the id's on each component though.

## Example:
```json
{
   "flags": "NoReply",
   "content": "https://github.com/C0D3-M4513R.png?size=256 Links may or may not be embedded depending on permissions, if there are embeds already present and how discord is feeling", 
   "components": [
       [
          {"type": 2, "label": "something else", "style": 5, "url": "https://google.com"},
          {"type": 2, "label": "something else 2", "style": 5, "url": "https://google.com"}
       ]
    ],
    "replace_embeds": [
    {
      "title": "Test",
      "description": "This is a test",
      "color": 2326507,
      "fields": []
    },
    {
      "title": "Test 2",
      "description": "Test2",
      "color": 2326507,
      "fields": [
        {
          "name": "Field name 1",
          "value": "Field value 1"
        },
        {
          "name": "Field name 2",
          "value": "Field value 2"
        },
        {
          "name": "Field name 3",
          "value": "Field value 3"
        },
        {
          "name": "Field name 4",
          "value": "Field value 4"
        },
        {
          "name": "Field name 5",
          "value": "Field value 5"
        }
      ]
    }
  ]
}
```