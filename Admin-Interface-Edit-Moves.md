# Admin Interface “Edit Moves”

> _Note:_ According to the default configuration, the stones from the last 3 moves are always analyzed. Stones that are manually modified are marked so they will not be overwritten. If stones are deleted, this mark cannot be set, which means that in the following move the deleted stones might be detected again. This usually results in “Unknown Moves”. To avoid this, it is recommended to delete stones only after two further moves.
>
> The analysis of previous moves can also lead to corrections of those moves if better stone recognition is possible.

## Select Move

- In the “Move Table”, click the desired row.
- In the board image, click the desired stone (only recognized stones can be clicked).

==> The affected move will be highlighted in the “Move Table”, the image, and the grid.

## Blanks

- Enter Letter: In “Edit Blank”, enter the desired letter (uppercase/lowercase allowed).
- Set to Blank: In “Edit Blank” or “Move Table”, replace the lowercase letter with a ‘_’ and save.
- Delete a Blank: In “Edit Blank”, click Delete – the stone will be removed from the board.  
_Note:_ The stone may reappear in the following moves if a stone continues to be detected in that position. This carries the risk of an “Unknown Move”.
- Add a Blank: In the “Move Table”, insert a ‘_’ at the position of the blank for the relevant move.

## Modify a Move

- Select the desired row.
- Highlight and overwrite the value to be changed.
- Save the change with  or [Save].
- _Note:_ Letters are automatically converted to uppercase.
- _Note:_ Only one row can be changed at a time.

## Add Exchange Moves

- Select the desired row.
- Press the [Insert Moves] button.
- Two Exchange moves will be inserted before the selected move.

## Add a Challenge (incorrect challenge)

- Select the desired row.
- Press the [Challenge] button.
- A Challenge move will be added after the selected move (-10 points for the challenger).

## Add a Withdraw (successful challenge)

- Select the desired row.
- Press the [Withdraw] button.
- A Withdraw move will be added after the selected move (points of the move player are removed, and the stones are taken off the board).

## Switch Challenge ↔ Withdraw

- Select the desired row.
- Press the [Toggle] button.
- The move will switch from Withdraw → Challenge or Challenge → Withdraw.

## Delete Challenge/Withdraw

- Select the desired row.
- Press the [Delete] button.
- The Withdraw/Challenge row will be deleted.

## Switch Regular Move → Exchange

- Select the desired row.
- Press the [Regular to Exchange Move] button.
- The selected move will be converted into an Exchange move.

## Switch Exchange → Regular Move

- Select the desired row.
- Enter Pos and Word of the regular move.
- Press [Save] or \<Enter\>.
- The selected move will be converted into a Regular move.

## Delete Moves

The following move types can be deleted:

- Withdraw
- Challenge
- Exchange
- Unknown

## Edit Moves

The following move types can be edited:

- Regular
- Exchange
- Unknown

## Use Case: A move was forgotten (2 moves missing)

- Insert two Exchange moves.
- Edit the two Exchange moves with the actual move data.

## Use Case: A move was not recognized and marked as Exchange

- Edit the Exchange move with the actual move data.

## Use Case: Correcting an “Unknown Move”

- Edit the “Unknown Move”.
- Press [Save] or \<Enter\>.
- _Note:_ Removed stones may reappear in later moves if stones are still detected in that position. This carries the risk of another “Unknown Move”.
- If moves are missing, add them via “Add Exchange Moves”.