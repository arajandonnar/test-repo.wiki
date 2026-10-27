starting of with obvious issues with the Repo.

yes the project is on a branch of the main commit

this is for a few reasons:
1. issues with a commit and push made on the 19th of October broke large portions of the components inside the project
2. subsequent issues compounded on the 21st and 23rd of October in an attempt to fix these issues

the solution to these issues was to create a branch of the main Repo (this may cause issues for me long term) and build the project through that branch

***

Now for the commit in of itself

this commit made 3 of the four UI components fully operational
these were
1. Holding screen
2. Main Menu
3. Lockin screen

the settings menu is accessible during runtime testing though settings cant be changed yet

the Holding screen operates through responding to direct input from the player by reading if the left mouse button(LMB) was pressed.
when it is it will destroy the holding screen and open the main menu.

the main menu has 3 buttons
play
settings
quit

implementing the play buttons functionality was simple on paper PlayClicked(){ "open the level"} using knowledge i had already obtained from using unreal engines blueprint system i knew i needed to call a function to then open the scene i needed
with a quick google search this was found: 
[Unity Developer Materials on how to load scenes](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/scenemanagement/scenemanager/loadscene) 
which gave me the function i needed to get play to work as needed

implementing the quit bttons functionality was a similar affair QuitClicked(){"quit the game"} with similar concepts know from unreal engine i knew i required a specific function that closes the game
and so with another google search this was found:
[Unity Dev Forum with user asking how to implement a quit function](https://discussions.unity.com/t/how-do-i-create-a-exit-quit-button/142125/3)
the implementation was a success though at the time i did not believe so as it wasnt stopping the game from running in editor so again i went to google and found my answer: 
[Unity Dev Forum wioth user asking why application.quit() wasnt working](https://discussions.unity.com/t/application-quit-not-working/130493/6)
i learned that if application.Quit() did work in editor that the editor itself would have closed so that answered that question
now i then remembered that there was another prefab component in the template pack needed for implementation. 
now comes the Lockin screen this is intended as a confirmation screen before you accidentally quit the game without intending to.
i adjusted the code to instead instantiate the Lockin screen 
`
 public void OpenLockin()
     {
     uiElement = Instantiate(ConfExit);
     uiElement.transform.SetParent(canvasTransform, false);
     Debug.Log("You REALLY WANT TO LEAVE ?");

     if (uiElement.TryGetComponent<Lickin>(out Lickin LockIn))
     {
         LockIn.UIScripterReference = this;
     }

 }`
with the lockin screen instantiated thenb i could implement the yes and no components

in this case clicking yes would trigger the application.quit() code 
and clicking no would destroy the Lockin screen and re instantiate the Main Menu

the settings button destroys the Main Menu and instatiates the Settings menu
with the back button on the far right destroying the settings menu and reinstatiates the Main Menu
