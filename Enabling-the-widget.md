1. Using `/devtools` -> Other -> Explore account data in Element Web, edit the `m.widgets` account
   data event to have the following content:

   ```json 
     "Replace both instances of '@you:matrix.server.name' with your own matrix account name"
   ```

   ```json
   {
       "stickerpicker": {
           "content": {
               "type": "m.stickerpicker",
               "url": "https://j-ude.github.io/stickerpicker/web/?theme=$theme",
               "name": "Stickerpicker",
               "creatorUserId": "@you:matrix.server.name", 
               "data": {}
           },
           "sender": "@you:matrix.server.name",
           "state_key": "stickerpicker",
           "type": "m.widget",
           "id": "stickerpicker"
       }
   } 
   ```

    If you do not yet have a `m.widgets` event, simply create one with 'Send custom account data event':
![image](https://github.com/j-ude/stickerpicker/assets/156148753/1e9ca76a-f23d-414b-b08b-1a1ae3a20439)

    

    The `theme=$theme` query parameter will make the widget conform to Element's
    theme automatically. You can also use `light`, `dark` or `black` instead of
    `$theme` to always use a specific theme.

  
2. Open the sticker picker and enjoy the fast sticker picking experience.

[1]: https://matrix.org/docs/spec/client_server/latest#put-matrix-client-r0-user-userid-account-data-type
