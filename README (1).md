# Choose Your Own Adventure — Minimal Python Template

A small, data-driven command-line "choose your own adventure" game.

Features
- Story defined in `scenes.json` (easy to edit or extend).
- Choices may add/remove items to inventory.
- Choices can require items to be available.
- Simple commands: `q` (quit), `r` (restart), `i` (show inventory).

Requirements
- Python 3.7+

Run
1. Open a terminal.
2. Run: `python3 game.py`

How to extend
- Edit or add scenes in `scenes.json`.
- Each scene has:
  - `id` (string)
  - `title` (string)
  - `text` (string)
  - `choices` (array of objects), each choice:
    - `description` (string)
    - `next` (scene id to go to)
    - optional `required_item` (string)
    - optional `add_item` (string)
    - optional `remove_item` (string)
  - optional `ending` (true) to mark story end

Example choice:
{
  "description": "Open the chest",
  "next": "treasure",
  "required_item": "key",
  "add_item": "gold"
}

License
- Public domain / use however you like.