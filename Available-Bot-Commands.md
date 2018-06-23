# Available DiscordBot Commands

The following document will list the commands in the order that they appear in the source.

Current Commands
+  [[lmgtfy|#lmgtfy]]
+  format
+  catuscode
+  reddit
+  horoscope
+  play
+  fccc
+  mdn
+  phpdoc

#lmgtfy
### src/commands/assistants/LmgtfyCommand.js   
**lmgtfy** let me google that for you - Google for slow people

_examples_  
+   lmgtfy js vs python  
+   lmgtfy How do I google something?  

### src/commands/code/FormatCommand.js  
**format** Formats code in the provided language  

_examples_  
+  format js console.log("hello world!");
+  format go fmt.Println("Hello World!")

### src/commands/fetch/CatusCodeCOmmand.js  
**catuscode** Loads an cat-related picture demonstrating various HTTP status codes  

_examples_  
+  catuscode 500
+  catuscode 301

### src/commands/SubredditTopCommand.js  
***reddit** Pulls top posts from reddit

_examples_
+  reddit news hot hour 3
+  reddit javascript rising week 10

### src/commands/fun/horoscope.js  
**horoscope** Gets a daily horoscope for your astrological sign  

_examples_
+  horoscope capricorn

### src/commands/music/PlayCommand.js  
**play** plays a video from youtube at the provided full url

_examples_
+  play https://youtu.be/dQw4w9WgXcQ

### src/commands/scrapers/FCCCommand.js  
**fccc** Scraps fcc challenge descriptions

_examples_
+  fccc https://www.freecodecamp.org/challenges/add-two-numbers-with-javascript

### src/commands/scrapers/MDNCommands.js  
**mdn** Loads documentation from Mozilla Developer Network based on keywords

_examples_
+  mdn array slice

### src/commands/scrapers/PHPDocCommand.js  
**phpdoc** Loads documentation from PHP.net based on keywords

_examples_
+  phpdoc strlen