Mission File System

The arm stores .mission files internally and can execute sequences of commands.

Create File
{"T":220,"name":"mission_a","intro":"test mission"}

Append Step
{"T":222,"name":"mission_a","step":"{\"T\":104,... }"}

Insert Step
{"T":225,"name":"mission_a","stepNum":3,"step":"{\"T\":114,\"led\":255}"}

Playback
{"T":242,"name":"mission_a","times":3}
