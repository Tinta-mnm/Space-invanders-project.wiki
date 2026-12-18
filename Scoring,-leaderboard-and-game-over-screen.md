My Responsibilities:
i was responsible for the scoring system (this included assigning points to each type of alien, adding these points to the score, and implementing the high score which was the highest score achieved in the file). the game over/win screen, a reset function which let the user play again (by pressing "R") and a top 5 leaderboard that was saved to a separate file. i wrote these in score.py and leaderboard.py which was merged to final.py, score.py was later adjusted as time went on and i understood more

What i built:

Scoring - Each alien type is stored in the ALIEN_TYPES list with a colour and a point value assigned (key and value), so when the user hits an alien (in the collision section of the main loop), the according amount of points are added
<img width="949" height="71" alt="Screenshot 2026-12-18 at 11 25 27" src="https://github.com/user-attachments/assets/6f8f1cd9-9810-4bc4-ba67-8aa9116c6bc6" />

High score - hi_score is loaded from leaderboard.txt at the start of when the game runs with leaderboard.get_hi_score(). while the game is played its updated with hi_score = max(hi_score, score), initially i used 
if score > hi_score: 
hi_score = score
but once i learnt what max did i thought it would look cleaner. Anyway, this is so the HUD shows the new high score as soon as the score surpasses it
<img width="287" height="104" alt="Screenshot 2026-12-18 at 12 38 24" src="https://github.com/user-attachments/assets/c7ef2c08-256e-4149-9732-5035d508e820" />

HUD - the score and high score are drawn at the top of the screen as 6 digit numbers, using f"{scoring_varibale:06d} and the remaining lives are shown at the bottom
<img width="626" height="151" alt="Screenshot 2026-12-18 at 12 39 14" src="https://github.com/user-attachments/assets/3662c165-0cd7-4153-9e93-cfe087c9ab45" />

Game over and win screen - when game_over is True, the game stops updating and shows the result. Either "GAME OVER" in red or "YOU WIN" in green, "NEW HIGH SCORE!" is printed if the score is higher than hi_at_start, this is also where the leaderboard is shown, the score is saved once per game at the end using score_saved.
<img width="659" height="514" alt="Screenshot 2026-12-18 at 12 39 45" src="https://github.com/user-attachments/assets/76790667-4a54-42f8-92d9-4b3a36476429" />

Reset - the reset_game() rebuilds the aliens and barriers, clears both bullet lists, and resets the score, lives, player position, alien direction, invulnerability and timers, i also implemented a "Press R to restart" prompt which allows the user to start a fresh game without having to reopen 
<img width="671" height="646" alt="Screenshot 2026-12-18 at 12 42 13" src="https://github.com/user-attachments/assets/34821487-1b6e-47b5-8448-7250881386ce" />
<img width="350" height="18" alt="Screenshot 2026-12-18 at 12 43 15" src="https://github.com/user-attachments/assets/5ccfec88-acdf-4632-8c14-3810a9c95fd9" />

Leaderboard - (in leaderboard.py)
for the leaderboard i used 4 functions
get_hi_score() returns the first line of leaderboard.txt.
get_top_five() reads all five scores into a list.
update_leaderboard(score) compares the new score against the saved ones, inserts it in the right place, moves lower scores down, and writes the five scores back to the file.
showleaderboard(screen, top_scores) shows the "TOP 5" list on the game over screen.

leaderboard.txt starts with 5 lines of 0



Design and changes:
i kept some of my earlier code as documentation but i forgot to keep the rest because i hadnt thought of doing that 
as previously mentioned i changed how the high score would update, though, its essentially the same in practise.

In the game over screen it took a long time to get the leaderboard to show, because the top five were never loaded. After i did manage to get it to show the first version saved the score and then reloaded only the high score. 
now after saving, the final version also calls get_top_five() and stores the result in top_scores, which showleaderboard() draws. Now the user sees their ranking immediately after the game ends.

Rebuilding the barriers in reset_game().
Originally i tried to rebuild the barriers with a loop over NUM_BARRIERS and a space value but because i forgot to define it i kept getting errors which made me think i did it wrong so i just remade the barriers at fixed positions (the same ones used at the start)   
"""for i in range(NUM_BARRIERS):
        barriers.append(Barriers(spacing*(i+1) - 24, BARRIER_Y))"""
    for barrier in barriers: # clear up loop
        del barrier
    barriers.clear()
    barrier1 = Barriers(64,BARRIER_Y)
    barrier2 = Barriers(244,BARRIER_Y)
    barrier3 = Barriers(424,BARRIER_Y)
    barrier4 = Barriers(604,BARRIER_Y)

    barriers = [barrier1, barrier2, barrier3, barrier4]

Respawn invulnerability - 
i changed the FPS so i could check the leaderboard faster but i changed it back once i was done 
respawn_timer > FPS / 2 to respawn_timer > FPS


Testing - Everything seems to work as intended 
shooting each colour alien assigns the right points to the score
if you beat the high score during a game the high score will update along with your score
losing all lives shows game over screen along with my 5 space leaderboard
destroying every alien shows you the win screen
if you finish with the highest score it shows you "new high score"
closing and reopening the game still keeps your past highest scores
pressing R resets the game and your score
and scores appear in order

Thank you
Ariane korangi    #22602234

this is all the old code i kept, originally i was going to set a timer but decided against because ive played alot more games with a button used

#if score exeeds current high score, then it'll update--kept my previous code as documentation
if score > hi_score:
    hi_score = score


    """for i in range(NUM_BARRIERS):
        barriers.append(Barriers(spacing*(i+1) - 24, BARRIER_Y))"""
    for barrier in barriers: # clear up loop
        del barrier
    barriers.clear()
    barrier1 = Barriers(64,BARRIER_Y)
    barrier2 = Barriers(244,BARRIER_Y)
    barrier3 = Barriers(424,BARRIER_Y)
    barrier4 = Barriers(604,BARRIER_Y)


#Display for game over or winning the game (and score)  #311
if game_over or game_won:
    if not score_saved:
        leaderboard.update_leaderboard(score)
        hi_score = leaderboard.get_hi_score()
        score_saved = True

    game_over_timer += 1
    font_big = pygame.font.Font(None, 56)
    font_sm = pygame.font.Font(None, 32)
    msg = "GAME OVER" if game_over else "YOU WIN!"
    text = font_big.render(msg, True, RED if game_over else GREEN)
    restart = font_sm.render("Press R to Restart", True, WHITE)
    screen.blit(text, text.get_rect(center=(SCREEN_WIDTH//2, SCREEN_HEIGHT//2)))
    screen.blit(restart, restart.get_rect(center=(SCREEN_WIDTH//2, SCREEN_HEIGHT//2 + 60)))

    final = font_sm.render(f"Score: {score}", True, WHITE)
    screen.blit(final, final.get_rect(center=(SCREEN_WIDTH//2, SCREEN_HEIGHT//2 + 100)))
    if score > hi_at_start:
        new_hi = font_sm.render("NEW HIGH SCORE!", True, YELLOW)
        screen.blit(new_hi, new_hi.get_rect(center=(SCREEN_WIDTH//2, SCREEN_HEIGHT//2 + 140)))
