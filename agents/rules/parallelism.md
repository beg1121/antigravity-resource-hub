# Parallel Conversation Rules

To run multiple conversations safely in the same workspace:
1.  **Branch Isolation**: Every new conversation MUST create a dedicated git branch using the conversation ID (e.g., `git checkout -b feature/conv-ID`).
2.  **Commit Often**: Agents should commit their progress to their specific branch to avoid data loss.
3.  **Conflict Resolution**: When merging, the agent should proactively check for conflicts in shared configuration files like `.agents/rules/`.
4.  **State Management**: Use the `conversation-id` as a prefix for any temporary or state-tracking files created in `/tmp/`.
