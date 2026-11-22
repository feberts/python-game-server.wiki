Adding a new game is easy. You derive from a base class and override its methods. The easiest way to add a game is to use the template (`server/games/template.py`), which is structured like a tutorial.

These are the required steps:

1. Create a new module in `server/games/`
2. Implement a game class derived from `AbstractGame`
3. Override the required methods
4. Add the new class to the list of games (`server/games_list.py`)

No API changes are needed when adding new games. It was designed to work with any game. The function to submit moves accepts arbitrary keyword arguments (`**kwargs`). These are sent to the server and passed to the game class as a dictionary. The game state is also returned as a dictionary. This allows for a maximum of flexibility.
