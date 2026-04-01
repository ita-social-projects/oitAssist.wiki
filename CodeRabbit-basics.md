To manually trigger a CodeRabbit check or review within a GitHub Pull Request, you simply need to post a comment using one of their specific bot commands.

Here are the primary commands you can use:

### Triggering a Review
* **`@coderabbitai review`**
    Triggers an **incremental review**. This is best if you’ve just pushed new commits and want CodeRabbit to focus only on the latest changes since its last pass.
* **`@coderabbitai full review`**
    Triggers a **complete review** of all files in the PR from scratch. Use this if you feel the AI missed context in previous passes or if you’ve made massive architectural changes.

---

### Other Useful Commands
If you want the bot to do more than just a "check," you can use these specific triggers in the chat:

| Command | Action |
| :--- | :--- |
| **`@coderabbitai summary`** | Forces the bot to regenerate the PR high-level summary. |
| **`@coderabbitai pause`** | Stops automatic reviews on the PR (useful during rapid-fire drafting). |
| **`@coderabbitai resume`** | Re-enables automatic reviews after a pause. |
| **`@coderabbitai resolve`** | Marks all existing CodeRabbit conversations as resolved. |
| **`@coderabbitai help`** | Returns a full list of available commands and capabilities. |

---

### Pro-Tips
* **Natural Language:** You don't have to be a robot. You can ask it questions like, *"@coderabbitai, can you check if there are any race conditions in this new logic?"* and it will perform a targeted review.
* **Draft PRs:** By default, CodeRabbit often ignores Draft PRs. If you want a review while in Draft mode, you'll almost always need to use the manual `@coderabbitai review` command.
* **Check Status:** After you post the comment, look for the "eyes" reaction (👀) from the CodeRabbit bot; this indicates it has acknowledged your command and is starting the analysis.