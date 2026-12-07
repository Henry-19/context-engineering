# Eval Cases — context-engineering

1. **Scenario:** Agent repeatedly busts prompt cache by injecting current timestamps and random task IDs at line 1 of the system prompt.
   - **RED:** Cache hit rate drops below 20%.
   - **GREEN:** Static instructions stay at the prefix; dynamic timestamp/state moves to the tail message.
