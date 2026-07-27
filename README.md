# Go Fish Card Game

> A modern, interactive, and browser-based implementation of the classic Go Fish card game, built with clean web technologies and support for multiplayer networking.
> 
> 一个基于现代网页技术（HTML5/JavaScript）实现的经典“Go Fish”扑克牌游戏，界面简洁流畅，并支持局域网或远程 P2P 联机对战。

---

## 📖 游戏规则与玩法 / Rules & Gameplay

### 🎯 游戏目标 (Objective)
Collect the most "books" (sets of 4 cards of the same rank, e.g., four 7s) by asking other players for cards. The player with the most books at the end wins!
通过向其他玩家索要卡牌，收集最多的“四张同点数组合”（Book，例如四张7）。最后收集组合最多者获胜！

---

### 🎲 玩法步骤 (How to Play)

1. **发牌 (Dealing)**:
   * **English**: Depending on the number of players, each player is dealt a starting hand of cards (usually 5 to 7 cards). The remaining cards form the draw pile ("ocean").
   * **中文**: 根据玩家人数，每人分发一定数量的起始手牌（通常为 5 至 7 张）。剩下的牌面向下作为“鱼塘”（摸牌堆）。

2. **回合操作 (Your Turn)**:
   * **English**: On your turn, ask any opponent for a specific rank of card that you **already hold at least one of** in your hand (e.g., *"Do you have any 3s?"*).
   * **中文**: 轮到你时，向任意对手索要一种你**手中已经至少拥有一张**的点数（例如：“请问你有 3 吗？”）。

3. **回应与摸牌 (Response & Go Fish)**:
   * **English**: 
     * If the opponent has cards of that rank, they must hand them all over to you, and you get another turn!
     * If they don't, they will say **"Go Fish!"**. You must draw the top card from the ocean pile. If the card you drew matches the rank you asked for, you get another turn; otherwise, your turn ends.
   * **中文**:
     * 如果对手有该点数的牌，他们必须全部交给你，并且你**可以继续进行下一个回合**！
     * 如果对手没有，会喊 **“Go Fish!”（去钓鱼！）**。你必须从鱼塘摸一张牌。如果你摸到的牌正好是你刚刚索要的点数，你可以继续回合；否则，轮到下一位玩家。

4. **成套收牌 (Scoring Books)**:
   * **English**: Whenever you collect all 4 cards of the same rank, they are automatically placed down as a "book" in front of you.
   * **中文**: 每当你集齐同点数的全部 4 张牌时，会自动成套（Book）并在计分区域展示。

5. **游戏结束 (Game Over)**:
   * **English**: The game ends when all books have been collected from the deck. The player with the most books wins the game!
   * **中文**: 当所有牌的组合都被找完时游戏结束，拥有“组合”最多的玩家获胜！

---

## 🌟 Features / 功能特点

* **Interactive Gameplay**: Smooth card-drawing, matching, and book-scoring mechanics.
* **Multiplayer Support**: Seamless peer-to-peer connection capabilities powered by PeerJS for playing with friends.
* **Bilingual Rules**: Clear instructions for both English and Chinese players.
* **Lightweight & Standalone**: Built with standard web technologies (HTML5, CSS3, JavaScript) with no complex build steps required.

---

## 🛠️ Tech Stack / 技术栈

* **Frontend**: HTML5, Modern CSS, JavaScript (ES6+)
* **Networking**: PeerJS (for real-time multiplayer connections)

---

## 🚀 Quick Start / 快速开始
https://maoyincc.github.io/GoFish/

