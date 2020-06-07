# NFA_e-transitions

This project is about NFA (non deterministic finite automaton) without and with e transitions.

The following NFA without e transitions was used as an example:
![Screenshot 2020-06-07 at 7 05 23 PM](https://user-images.githubusercontent.com/32577771/83974189-1372d200-a8f4-11ea-87e5-af0775b3efc5.png)

The following NFA with e transitions was used as an example:
![Screenshot 2020-06-07 at 7 32 36 PM](https://user-images.githubusercontent.com/32577771/83974399-bb3ccf80-a8f5-11ea-90a6-a42d81f4fec9.png)


The following steps explain the algorithm's function:

The input file contains all the details for the creation of the automaton in a specified form. 
- The algorithm saves the initial state, the final states and the possible transitions. 
- Then it initializes the arrays of the current and future states.
- The user can enter an input symbol or a sequence of symbols. Pressing "Enter" completes the process.
- A message then is printed, showing if the automaton has ended in an accepting state or not.
- Later, the user can enter again a new symbol or a sequence of symbols.
- The user can shut down the program by selecting "Cancel" from the UI or by closing the window. 

Important note #1:

- Space was used to represent the absence of a symbol.
- For a wrong transition, the message "Error" is shown.
