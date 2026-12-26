1. Start session
```tmux```

2. Panes
    2.1 Make panes
    ctrl + b(cb) then % -> side by side
    cb + " -> bottom

    2.2 Navigating panes
    cb + nav keys

    2.3 Deleting panes/Windows
    ```exit```

3. Windows
    3.1 New Windows
    cb + c

    3.2 Moving between windows
    cb + [digit associated]

    3.3 Rename Windows
    cb + ,

    conceptL One Windows ->Multiple panes

4. Sessions
    4.1 Detaching Session
    cb + d
    
    4.2 View Session
    ```tmux ls```
    
    4.3 reattach session
    ```tmux attach -t <nameOftheSession>``` -t -> target
    
    4.4 Rename sessions
    ```tmux rename-session -t <currentSession> <newSessionName>```
    
    4.5 New session with name
    ```tmux new -s <sessionName>```
    
    4.6 Deleting Session (without being in a session)
    ``` tmux kill-session <sessionName>```
