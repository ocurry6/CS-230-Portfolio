# Draw It or Lose It | CS 230

[Read the software design document](CS230_Project_Three_Software_Design.docx)

## The client and the game

The Gaming Room wanted to bring its Android drawing game to desktop and mobile browsers. In each of four one-minute rounds, players see a drawing appear over the first 30 seconds. The design had to support multiple teams, keep names unique within the right group, and give everyone the same opportunity to guess.

## What worked well

I think my strongest section was the example of a player switching from Wi-Fi to cellular with 12 seconds left. It gave me a practical way to explain why the server should control the clock. The player needs to see the current drawing and whether the team already guessed, even if a different server handles the new connection.

## How the design helped me code

Drawing the relationships between Game, Team, and Player helped me decide where to check names. Two players on different teams can share a name, so searching every player in the game would reject a valid registration. Starting with the ownership rules made it easier to decide which collection the Java code should search.

## What I would revise

I would add a sequence diagram for a guess that reaches the server just before a connection drops. I would show the database accepting the guess, the confirmation getting lost, and the phone retrying. A test should confirm that the team receives its original result and the score changes only once.

## How player needs shaped the design

Fairness matters more to players than which machine handles a request. That led me to recommend a shared deadline, a single recorded closing guess per team and round, and sending only the parts of the drawing that players should already see. A player on a slower phone should still be able to tell how much time remains and whether a guess counted.

## How I would approach a similar project

I started with the game rules, mapped them to objects, and compared hosting and client options. A Java singleton can coordinate one running instance, but a second instance has its own copy. I recommended database constraints for shared rules. Next time I would build a small two-client prototype early and measure what happens when both clients register the same name or reconnect near a deadline.

*AI acknowledgment: OpenAI ChatGPT assisted with drafting and organizing this reflection using the course project.*
