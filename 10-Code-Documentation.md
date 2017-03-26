The documentation of the “Battleship” swingame codes base:
Generally, tt is simple, easy to understand, and organized very well. Although some of it aren’t yet completely documented.
There are lots of documentation aspects that we could investigate:

## **Classes**
In the classes documentation, there is always a summary to explain what is the class is about. The summary was explained in a short, detailed, and clear ways so that it can be easy to understand by the other developers.
Example:
''' <summary> The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.</summary>
[GameController.vb, lines 3-7]

## **Properties**
In the properties documentation, there is always the explanation about the value and return.
The value explain about the value of the property, which tells us about what is the property is about.
The return explain about the return value of the property, what are we expecting to get if we called the property.	Summary:
''' <summary> Returns the human player. </summary>
[GameController.vb, lines 30-32]
Value:
''' <value>the human player</value>
[GameController.vb, lines 33]
Returns:
''' <returns>the human player</returns>
[GameController.vb, lines 34]

## **Structures**
In the structure documentation, there is always summary for it to explain the structure.
''' <summary> The score structure is used to keep the name and score of the top players together. </summary>
[HighScoreController.vb, lines 14-17]

## **Modules**
In the modules documentation, there is always summary and remark to explain about the modules. There are also parameter explanations as well.
The summary explain about what the module do, what can we expect the module to function.
The remark provide extra information about the module where needed. Just similar to commenting it.
The parameter explanation is showing each of the parameter are, and which it indicates to.
Summary:
''' <summary> Starts a new game.</summary>
[GameController.vb, lines 60-62]
Remarks:
''' <remarks> Creates an AI player based upon the _aiSetting.</remarks>
[GameController.vb, lines 63-65]
Params:
''' <param name="sender">the grid that changed</param>
''' <param name="args">not used</param>
[GameController.vb, lines 105-106]

## **Details**
### General:
Inside the modules, there are lots of small documentation just explaining about the code statements. The codes can be various, such as looping, conditional, and declaration statements. Each of them are documented by giving a comment about what it is, or what it should do.
There are also documentation about the handler statements, which is for giving a handle to an object if it get inputs or reactions.
**Conditional statement:**
'create the players
        Select Case _aiSetting
            Case AIOption.Medium
                _ai = New AIMediumPlayer(_theGame)
            Case AIOption.Hard
                _ai = New AIHardPlayer(_theGame)
            Case Else
                _ai = New AIHardPlayer(_theGame)
        End Select
[GameController.vb, lines 72]
**Looping statement:**
'Game Loop
        Do
            HandleUserInput()
            DrawScreen()
        Loop Until SwinGame.WindowCloseRequested() = True Or CurrentState = GameState.Quitting
[GameLogic.vb, lines 11]
**Declaring statement:**
'Create the game
[GameController.vb, lines 69]
**Handler Statement:**
'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged
AddHandler _ai.PlayerGrid.Changed, AddressOf GridChanged
[GameController.vb, lines 84]
**Etc:**
'deploy the players
[GameController.vb, lines 188]
'Opens a new Graphics Window
[GameLogic.vb, lines 3]

## **Resources**
The resources documentation in the codes are also explained in short and clear explaination.
Load resources:
'Backgrounds
NewImage("Menu", "main_page.jpg")
NewImage("Discovery", "discover.jpg")
NewImage("Deploy", "deploy.jpg")
[GameResources.vb, lines 14-17]


However, we have found that not all of statements and modules are explained, while each of classes are summarized.
For the detailed codes documentation in each main files:

**DeploymentController.vb**
Classes: summarized. [lines 3-7]
Modules: summarized and remarked. [lines 32-39, 77-84, 108-111, 155-158] 
Statements: Documented only on the confusing statements. (Ex: lines 90, 97, 115, 126, etc)
Total line codes: 171

**DiscoveryController.vb**
Classes: summarized. [lines 3-5]
Modules: summarized and remarked. [lines 8-14, 25-27, 45-47] 
Statements: Documented only on the confusing statements. (Ex: lines 33)
Total line codes: 68

**EndingGameController.vb**
Classes: summarized. [lines 3-6]
Modules: summarized and remarked. [lines 10-12, 24-27, 108-111, 155-158] 
Statements: -
Total line codes: 37

**GameController.vb**
Classes: summarized. [lines 3-7]
Modules: most are summarized and remarked. [lines 18-23, 30-34, 41-45, 60-65, etc] 
Statements: Documented only on the confusing statements. (Ex: lines 72, 84, 96, etc)
Total line codes: 335

**GameLogic.vb**
Classes: -
Modules: -
Statements: Documented. (Ex: lines 3, 6, 11, 19, etc)
Total line codes: 22

**GameResources.vb**
Classes: -
Modules: some are summarized and remarked in the beginning only. [lines 53-57, 63-67, 73-77, 83-87, 105-108] 
Statements: Documented only on the resources load. [lines 14, 19, 26, 33]
Total line codes: 265

**GameState.vb**
Classes: summarized. [lines 1-5]
Modules: summarized. [lines 8-10, 13-15, 18-20, 23-25, 28-30, etc] 
Statements: No need.
Total line codes: 47

**HighScoreController.vb**
Classes: summarized and remarked. [lines 4-9]
Structure: summarized. [lines 14-17]
Modules: summarized and remarked. [lines 40-49, 78-87, 104-106, etc] 
Statements: Documented only on the confusing statements. (Ex: lines 116, 123, 154, etc)
Total line codes: 189

**MenuController.vb**
Classes: summarized. [lines 3-7]
Structure: summarized. [lines 11-16]
Modules: summarized and remarked. [lines 51-53, 58-60, 70-75, 80-86, etc] 
Statements: Documented only on the confusing statements. (Ex: lines 96, 104, 173, etc)
Total line codes: 270

**UtilityFunctions.vb**
Classes: summarized. [lines 1-4]
Modules: summarized and remarked. [lines 37-44, 62-67, 72-76, 86-99, etc] 
Statements: Documented only on the confusing statements. (Ex: lines 51, 53, 106, etc)
Total line codes: 270


Once the codes are converted, we need to fix some of the codes that are described in the list of functional issues. To fix it, we should understand about the codes first, what it is for and what other codes are related to it, so that we can understand clearly about the codes and change the one needed to be changed. It is very helpful that some of the codes are documented, even if some of those aren’t clearly documented. It can help us to understand the other codes that haven’t yet documented. Along with that, we can provide more documentation to those codes that haven’t yet completely documented. It is not easy to understand other developer codes, but with some of the documentation provided, it can be more easily to understand.