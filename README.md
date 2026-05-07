# Claude-Calories
A simple and intuitive Calorie tracker that beats paid apps using Claude Projects, with a single prompt to build the entire project within your Claude app or web terminal, customised to your liking. Now featuring 10+ commands! 

Unlike traditional calorie apps, this works with no download, is more intuitive to use without needing to enter details of individual foods manual, the bot automatically figuring out  

This app serves as an illustration of the power of Micro-Tools for automating specific tasks, providing a strong framework to build on, as well as being an extremely useful little calorie tracker that I personally use.
Please feel free to try it out and reach out with any feedback. I'd love to see your own creations or anything customisations or optimisations you made using this as a base!  

## Instructions
To use this micro-tool, please create a new "Project" in Claude- on the sidebar choose Projects, and click "New project."

<img width="1466" height="581" alt="firefox_o0GKnLCqIC" src="https://github.com/user-attachments/assets/c9898c5f-fe98-4ee0-921f-843e8c137d49" />

Paste the prompt in instructions.txt, and you can immediately start tracking your calories. Feel free to make any modifications you want to fit your own personal use-case!
This works like a command line tool using natural language.

## Example usage:
"2 scoops vanilla ice cream, 2 waffles, 25g strawberries"
The AI will create a calorie table for you.

/append to add more to this table
/commit to commit the above table to the database (note: committing to the database is not automatic- by default it will just display the ascii table in the chat)

Start typing lists of food again to show the macros for a new combination of foods.
You don't need to say "Claude, please tell me the nutrient density of protein in 50g of nuts..." This is built into the prompt and the prompting overhead this is designed to bypass. 

Type /help to display all commands.
