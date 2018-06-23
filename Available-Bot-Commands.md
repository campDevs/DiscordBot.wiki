# Available DiscordBot Commands

The following document will list the commands in the order that they appear in the source.

Current Commands
+  [src/commands/assistants/LmgtfyCommand.js](#lmgtfy)
+  [src/commands/code/FormatCommand.js](#format)
+  [src/commands/fetch/CatusCodeCOmmand.js](#catuscode)
+  [src/commands/SubredditTopCommand.js](#reddit)
+  [src/commands/fun/horoscope.js](#horoscope)
+  [src/commands/music/PlayCommand.js](#play)
+  [src/commands/scrapers/FCCCommand.js](#fccc)
+  [src/commands/scrapers/MDNCommands.js](#mdn)
+  [src/commands/scrapers/PHPDocCommand.js](#phpdoc)

### lmgtfy  
Description: let me google that for you - Google for slow people  

_examples_
+   lmgtfy js vs python  
+   lmgtfy How do I google something?  

### format   
Description: Formats code in the provided language  

_examples_
+  format js console.log("hello world!");
+  format go fmt.Println("Hello World!")

### catuscode  
Description: Loads an cat-related picture demonstrating various HTTP status codes  

_examples_
+  catuscode 500
+  catuscode 301

### reddit  
Description: Pulls top posts from reddit

_examples_
+  reddit news hot hour 3
+  reddit javascript rising week 10

### horoscope  
Description: Gets a daily horoscope for your astrological sign  

_examples_
+  horoscope capricorn

### play  
Description: plays a video from youtube at the provided full url  

_examples_
+  play https://youtu.be/dQw4w9WgXcQ

### fccc  
Description Scraps fcc challenge descriptions  

_examples_
+  fccc https://www.freecodecamp.org/challenges/add-two-numbers-with-javascript

### mdn  
Description: Loads documentation from Mozilla Developer Network based on keywords

_examples_
+  mdn array slice

### phpdoc  
description: Loads documentation from PHP.net based on keywords

_examples_
+  phpdoc strlen