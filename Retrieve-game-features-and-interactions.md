The last thing that GameDescription class provide is a set of functions that describes the game more. The following table shows all different functions that can help you to understand and generate levels for the current described game:

| GameDescription functions | Description |
| --- | --- |
| ArrayList\<Types.ACTIONS> getAvailableActions(boolean includeNIL) | Get all the allowed actions to the player avatar in the current game. The input variable will either allow adding ACTIONS.ACTION_NIL to the list or not |
| ArrayList\<TerminationData> getTerminationConditions() |  |
| HashMap\<Character, ArrayList\<String>> getLevelMapping() |  |
| ArrayList\<InteractionData> getInteraction(String stype1, String stype2) |  |