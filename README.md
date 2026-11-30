# NextUp

My app helps gamers decide which games to purchase next by using data on past games played to determine what new games a certain individual would enjoy.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
My target market is all gamers, in need of a new exciting game to play, that are still scrolling on the recommended page. Finding a new game that you will actually enjoy is nearly impossible, but with the help of my app, you will be finding new games in no time.

## What it does
My app answers three questions:
1. **Sub-question 1:** Which games has this gamer enjoyed in the past? ( Based on hours played)
2. **Sub-question 2:** What genre of games does this gamer typically play? ( Based on game library) 
3. **Sub-question 3:** What are the most popular games out right now in their niche? (My idea)

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- Coming soon: Gemini API

## How to run it
First, create a gemini api key secret called GOOGLE_API_KEY and input it into your secrets tab in a google colab notebook. Then copy and paste each block of code from this repository. To run my code, all you have to do is input each game that you have in your steam library, and the amount of hours you have on that game (separated by a comma). Next, just run each following cell and see all the data about what kind of games you love playing, are what games you should try next!

EX:<img width="590" height="48" alt="image" src="https://github.com/user-attachments/assets/dd751c0d-8d1f-4132-8cf5-2be80d0d04b7" />


## Example output
<img width="480" height="221" alt="image" src="https://github.com/user-attachments/assets/f89b9ce7-7559-4dae-846a-9d58e5f5757f" />
<img width="493" height="257" alt="image" src="https://github.com/user-attachments/assets/ea3da07a-43b3-498e-83f7-7a7d58a5c4cb" />
<img width="365" height="185" alt="image" src="https://github.com/user-attachments/assets/0f766c24-b4f9-494f-9d93-6d51eaed6ede" />
<img width="545" height="241" alt="image" src="https://github.com/user-attachments/assets/629f415c-f20c-4e31-a74e-d4b094c4f3f7" />
<img width="685" height="242" alt="image" src="https://github.com/user-attachments/assets/4063ec3a-7bc3-49e9-8e68-6f85331d8ef0" />



## AI Use Disclosure
* **I used AI tools while completing this work:** Yes
* If yes:
  * **Tools used (include all): gemini/claude
  * **What I asked AI for (1-2 lines): I used claude to help me find the best ways to write each block of code to make it easy for anyone to use my product.
  * **What I added, changed, or fixed in the AI's output (1-2 lines): I had to change claude's output to allow for gemini api key use.
  * **What I designed and wrote entirely myself (1-2 lines): I used ai for majority of work but had it explain everything it was doing.
* **I understand every line of code I am submitting:** Yes.

## Author
Pierce Jennings
