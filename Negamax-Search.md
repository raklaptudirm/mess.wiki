A basic chess engine finds the best move in a position by recursively looking at all the moves possible in a position until it hits a terminal node, i.e. a position that is a win, loss or draw. For an ideal chess engine, we can give each of those cases an evaluation of 1, 0, and -1 and backpropagate to find the evaluation of non-terminal nodes. In any position, we can assume that the side to move will play the best possible move for itself. Thus in nodes where all the children are terminal nodes, we can use the score of the move with the best evaluation for the side to move as that node's score. This way, we can backpropagate to find the scores of all nodes.

In the ideal case, every leaf node of an engine’s search tree would be a terminal node, corresponding to a win, loss, or draw. The Shannon number, 10^120, is a conservative bound on the necessary size of the search tree from the start of the game needed in order to have all leaf nodes be terminal. This number far exceeds the number of atoms in the universe. Thus, the majority of nodes in the search tree are not terminal and must be handled via a static evaluation function. This function converts the board to an integer value, where a positive value indicates an advantage for the side to move. Thus after looking at all the moves a certain distance away from the root position, we can give all the non-terminal nodes their static evaluation as their score. Note in this case the mate score must be very large, so as to not confuse it with a static score.

This basic type of search can be implemented using the Negamax algorithm. Since one side's advantage is the other side's disadvantage, we can simply negate the score from the child's move to get its score from the opposite perspective.

```go
func (position *Position) Negamax(depth, plys int) (move.Move, eval.Eval) {
    switch {
    // terminal node checks
    case position.IsMate():
        // player got mated so a negative score
        // adding plys from root gives longer
        // mates better scores
        return -eval.Mate + plays

    case position.IsDraw():
        return eval.Draw

    // depth limit reached: return static eval
    case depth <= 0:
        return position.StaticEval()
    }

    // variables to keep track of
    // the best move and its score
    bestMove := move.Null
    bestEval := -eval.Inf

    moves := position.GenerateMoves()

    // move search loop
    for _, move := range moves {
        position.MakeMove(move)
        // recursively do a negamax search with
        // a shorter depth. The score is negated
        // to change its perspective from the
        // opponent to the side to move
        score := -position.Negamax(depth-1, plys+1)
        position.UnmakeMove()

        if score > bestEval {
            // better move found
            bestMove = move
            bestEval = score
        }
    }
    return bestMove, bestScore
}
```
This is the basic search algorithm used by most modern alpha-beta chess engines, including all of the top-level engines. This algorithm is however very basic and can be extensively improved upon with various pruning techniques.