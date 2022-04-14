```sh
qt.qpa.screen: QXcbConnection: Could not connect to display 133.11.230.63:0.0
Could not connect to any X display.
-------------------------------------------------------------------
PyCUDA ERROR: The context stack was not empty upon module cleanup.
-------------------------------------------------------------------
A context was still active when the context stack was being
cleaned up. At this point in our execution, CUDA may already
have been deinitialized, so there is no way we can finish
cleanly. The program will be aborted now.
Use Context.pop() to avoid this problem.
-------------------------------------------------------------------
```

just put `matplotlibrc`, containing
``` 
backend:agg
```

