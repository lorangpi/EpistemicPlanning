### Epistemic Planning Implementation

# Instructions:
Put a Header written "Search" at the top of the search file for the algorithm to use search mode
-s True to display info about the epistemic states and events (not recommended but for second example), -v True for plan search info
Using Breadth First Search Algorithm


# Extension of the Pink Panther problem with an additional Red Fox Policeman.
A Red Fox Policeman is added to the Pink Panther Problem. If Red Fox is aware (knows) that Pink Panther is leaving with the diamond it will be caught red-handed!
The Pink Panther has to distract the Red fox Policeman by throwing a pebble out of the vault when Pink Panther leaves the vault with the diamond. 
If Red Fox is not distracted he will catch the Pink Panther thief.
Throw pebble is an event model that has two events in his set of events. The one that is designated do nothing, the other one asserts that ¬d.
These two events are indistiguishable to Red Fox.
The goal: Pink Panther knows that (Red Fox doesn't know that PP has the diamond at the end, PP has the diamond and that PP is outside the vault).

Add -s True in addition to -v True to see both the information about the states, events and product update of the indistiguishable events and the search information respectively in real computation time.

# Commands

$ tar -xvf search_PierrickLorang.tar.gz

#---------------------------------------------------------Search-------------------------------------------------------------------------
#-------------------1st Run-------------Run with display--------------------To check product computation----------------------------------


$ cd /src
$ python3 main.py -f exampleBirthdayPresent -v True

or
python3 main.py -f exampleBirthdayPresent

or
$ python3 main.py -f examplePinkPanther -v True -s True

or
$ python3 main.py -f examplePinkPanther






#Rules:
#°Negated atoms or formulas should always remain inside parenthesis !(p), -(a&b), ¬(Op(a))...
#°Operators should be input as follow "Opi(f)", Op designates the modal operator, i the agent, f the formula.


#Language:
#formula
#    : LOWER_NAME              # atom
#    | formula OP_AND formula  # conjunction
#    | formula OP_OR formula   # disjunction
#    | '(' formula ')'         # parens
#    | '-(' formula ')'        # negation
#    | '¬(' formula ')'        # negation
#    | '!(' formula ')'        # negation
#    | 'Op(' formula ')'       # modal_operator
#    | 'Box(' formula ')'      # modal_operator
#    | 'B(' formula ')'        # modal_operator
#    ;
