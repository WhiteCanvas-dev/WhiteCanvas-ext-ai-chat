**English** | [日本語](README.ja.md)

# AI Chat

Adds a chat to the left panel. Ask in plain words to search your library, add tags, set ratings, or write memos.

![Searching for animal photos and adding a tag from the chat](docs/screenshot.webp)

## What it does

- Searches your library from a request in your own words, and shows the results as thumbnails
- Puts the query the AI used into the search bar with "Apply this query to the search bar"
- Adds and removes tags, sets ratings, and writes memos for you
- Shows what the AI is about to change and waits for "Run" or "Cancel" before it writes anything
- Can attach the thumbnail of the focused item to your message, so the AI can see it

AI Chat does not connect to an AI service by itself. It needs a provider extension: Claude Provider (Anthropic) or OpenAI Compatible Provider (OpenAI and compatible services, including local servers such as LM Studio and ollama).

## How to use

1. Enable a provider extension and enter its API key (or URL) in its settings.
2. Click the AI Chat icon in the icon rail to open the chat.
3. Choose a provider and a model at the top of the panel. ↻ re-detects providers or refreshes the model list.
4. Type a request and press <kbd>Enter</kbd> to send (<kbd>Shift</kbd>+<kbd>Enter</kbd> for a new line).

To show the AI an image, select it in the grid and check "Attach the focused media" before sending. The trash button clears the conversation.

## Settings

Change these under Settings → Extension → AI Chat. The labels are shown in Japanese.

| Setting | What it controls | Default |
|---|---|---|
| Default system prompt (既定のシステムプロンプト（変更不可）) | Shows the basic instructions sent to the AI every time. Read-only; follows the display language | — |
| Use the default system prompt (既定のシステムプロンプトを使う) | When off, only your additions are sent (the tool descriptions are always sent) | On |
| System prompt additions (システムプロンプト（追記分）) | Extra instructions, such as tone or how you like tags added. Added after the default prompt | Empty |
| Confirm before writing (書き込み（タグ付け・評価・メモ）の前に確認する) | Asks before tagging, rating, or editing memos | On |
| Allow attaching thumbnails (選択中のメディアのサムネイルを添付できるようにする) | Shows the "Attach" checkbox in the send area | On |
| Tool call limit (1 回の依頼でツールを呼べる最大回数) | How many times the AI may use its tools for one request before it stops | 8 |
| Thumbnails shown for results (検索結果のサムネイル表示数) | How many result thumbnails are shown in the chat | 12 |

The API key and model are set in each provider's settings.

## Good to know

- Your messages, and what the AI reads from your library (search results such as file names, tags and prompts, and any thumbnails it requests or you attach), are sent to the provider you choose. With a cloud service, this costs money according to that service's pricing.
- The AI uses the same tools as the MCP server, so the limits under Settings → MCP Server also apply here: "Exposed sources", "Excluded tags", and "Allow writes". Turn off "Allow writes" to make the AI read-only.
- The conversation is kept when you restart the app. Attached images are not saved with it.

## Source

Start with `manifest.json` and `plugins/main.js`.
