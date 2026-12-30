# Chat notes

## pi-session-2026-12-30T16-45-48-036Z_01a2c7d7-f281-7428-b7e0-c96b419b14be
In this session the LLM originally made a good suggestion for increasing MAX_OUTPUT_TOKENS to stop chats from being cut-off, when I asked to have it as an environment variable it provided me with the details to add it with other useful variables in a .env file but wasn't aware that the hardcoded variable it orgininally saw would overwrite this.

## pi-session-2026-12-30T19-42-04-237Z_01a2c879-53cb-7070-94c2-5b2109f66a43
This session got stuck in a loop. Need to investigate how to prevent this.

## pi-session-2026-12-30T20-04-16-750Z_01a2c88d-a8eb-758e-99bc-776bab547347
This session started well but the suggested fix was wrong, then it got stuck in a loop when directed closer to where it should be looking. Going to try chat with thinking off.

## pi-session-2026-12-30T20-39-50-339Z_01a2c8ae-3741-7142-befb-9e3e648eef05
This session suggested a fix which worked with tweaks in the rest of the code to pass engagement_id to it, then when I asked it to generate tests it started looping.