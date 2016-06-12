# Troubleshooting

## Semantic error, 498. Undefined continuation service in action

You have a non-exhaustive pattern matching -- not all of possible values returned from server are handled in the calling process. This problem can be also caused if you send a message without pattern matching in case that the server returns a value other than `ok`, e.g.:

    server S {
        var state : {state};
        
        { action } -> { value; state = :state }
    }
    var s = S () { state = :state };
    process P () {
        loop {
            s.action();
        }
    }