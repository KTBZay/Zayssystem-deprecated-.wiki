# How to use our package

1. Create a directory and run `npm init -y`
2. In the same cmd run `npm i zayssystem` OR `npm i zaysclient`
3. Go to [Developers](https://discord.com/developers) and grab your bots id and token
4. Create a config.json in the same folder
5. Add token and id to the file
```
 {
"token": "", 
"id": ""
}
```
6. Create a main.js file
7. Include our token and id by doing const {id, token} = require('./config')
8. Require the class Zayjs OR ZaysClient
```
 const {token, id} = require("./config")
 const {Zayjs} = require('zayssystem')
 /// or replace Zayjs with ZaysClient
```
9. Create the client
```
const client = new ZaysClient() OR new Zayjs()
```
10. Login the bot
```
client.create(data={id,token})
```

# Other features

`
client.get(url);
`
`
client.post(url, data = {form: {}})
`