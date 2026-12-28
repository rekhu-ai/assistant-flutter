# Changelog

All notable changes to `rekhu_assistant`. Versions follow [semantic versioning](https://semver.org).

## 0.3.0 · 28 December 2026

- **Scroll up to read a conversation from its first message.** The chat opens at the latest messages; near the top it reads the part before them and puts it above, the reader's place kept, until the beginning. It needs assistant-laravel 0.18 or assistant-node 0.12; with an older server the chat shows the last 30 messages as before.
- **`history(before:)`** on the client gives the part of the conversation before a place; `RekhuHistory.earlier` says how many messages come before the ones returned. `RekhuChatController` has `earlier`, `loadEarlier()` and `loadingEarlier` for a chat screen of your own.
- A conversation the controller already holds when the chat is shown opens at its latest message.

## 0.2.4 · 14 December 2026

- **A card's sentence reads as plain words.** The marks of bold, code and links no longer show on a card; a link keeps its text. On a confirm card the sentence is set in the size of the chat's text.

## 0.2.3 · 14 December 2026

- PROTOCOL.md follows the server packages: a confirm card carries the assistant's own sentence in `message` (assistant-laravel 0.17, assistant-node 0.11). The chat already shows a card's message above its buttons, so nothing changes in the package itself.

## 0.2.2 · 14 December 2026

- PROTOCOL.md follows the server packages: the rows of a confirm card are written for the user, a label and a text each (assistant-laravel 0.16, assistant-node 0.10). Nothing changes in the package itself.

## 0.2.1 · 10 December 2026

- PROTOCOL.md is word for word the one of the server packages again. Nothing changes in the package itself.

## 0.2.0 · 11 November 2026

- **Conversation history.** A signed-in user sees their earlier conversations in a list next to the chat: open one and go on in it, search, rename and delete. On a phone the list covers the chat and closes after a pick. It works right to left in Arabic. The public chat for visitors has no list.
- **New chat keeps the old one.** "New" now starts a new conversation without deleting the one before; deleting is its own action in the list.
- `RekhuAssistantClient`: `conversations()` (in pages, with search), `renameConversation()`, `deleteConversation()`, `open()` and `newChat()`. `RekhuHistory.history` says whether the user has a list.
- `RekhuChatController`: the list as state (`conversations`, `conversationsLoading`, `conversationsNext`, `conversationsQuery`), `loadConversations()`, `moreConversations()`, `open()`, `renameConversation()`, `deleteConversation()`, `newChat()` and `showConversations()`. The list is fetched again after each answer.
- New words for the list in English, Arabic and Dutch, all of them in `RekhuTexts`.
- `RekhuChatController.reset()` is deprecated: use `newChat()`. It no longer deletes the conversation. `client.forget()` still deletes the current one.

## 0.1.1 · 27 October 2026

- **Start free.** The README says how to begin: [create a Rekhu account](https://rekhu.com/register?ref=assistant-flutter) and it starts with $10 credit, no card needed, with links to the docs and pricing.
- The README says where the key comes from: a Rekhu account, a Laravel or Node.js project, and a key on its Connection tab.
- The public chat's address in the README carries the `api/` prefix that `routes/api.php` adds; the old example pointed at a route that does not exist there (404).

## 0.1.0 · 19 October 2026

- First release: Rekhu Assistant in a Flutter app, connected to your own back end (`rekhu/assistant-laravel` or `@rekhu/assistant-node`), protocol 1.
- `RekhuChat`: a ready chat screen or bottom sheet, with answers as they stream, steps, page buttons, confirm cards, quick questions and "New"; English, Arabic (right to left) and Dutch built in, your own words and colours on top.
- `RekhuChatController`: the chat as state, for a chat screen of your own design.
- `RekhuAssistantClient`: sign-in headers per call, the public chat for visitors with an anonymous id, the conversation kept in a store of your choice, failures in the user's language.
