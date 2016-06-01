Haskell-like guard syntax for conditions and explicit `wait` (conditions must be
exhaustive, conditions previously omitted must be marked with `wait`):

      p | state = :up -> { state = :down }
        | else        -> wait
