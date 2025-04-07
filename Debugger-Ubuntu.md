```{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Jellyfin Media Player",
            "type": "cppdbg",
            "request": "launch",
            "program": "/usr/local/bin/jellyfinmediaplayer",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": true,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "miDebuggerPath": "/usr/bin/gdb"
        }
    ]
}```