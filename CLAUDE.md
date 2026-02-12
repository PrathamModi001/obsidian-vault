# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an Obsidian vault containing technical interview preparation materials focused on:
- **DSA (Data Structures & Algorithms)**: LeetCode-style problem solutions organized by topic and difficulty
- **HLD (High-Level Design)**: System design concepts and interview preparation guide

**Not a code project**: This repository contains markdown notes and code snippets for learning purposes, not a buildable/runnable application.

## Structure

```
.
├── DSA/                           # Algorithm problem solutions
│   ├── 0. Sorting/                # Sorting algorithms
│   ├── 1. Arrays/                 # Array problems (Easy/Medium/Hard)
│   ├── 2. Binary Search/          # Binary search variants
│   ├── 3. Strings/                # String manipulation
│   ├── 4. Linked List/            # Linked list operations
│   ├── Binary Trees/              # Tree traversal & problems
│   ├── Binary Search Trees/       # BST-specific operations
│   ├── Graphs/                    # Graph algorithms (BFS/DFS)
│   ├── Greedy/                    # Greedy algorithms
│   ├── Stack/                     # Stack-based problems
│   ├── Logical/                   # Logic puzzles
│   └── Basic Help/                # Common patterns (HashMap, etc)
├── HLD/                           # System design interview guide
│   └── HLD.md                     # Comprehensive HLD topics reference
└── .obsidian/                     # Obsidian app configuration
```

## File Format Conventions

Each DSA problem file follows this structure:
- Problem statement with input/output examples
- Solution code (primarily C++)
- Obsidian wikilink to parent topic (e.g., `[[DS - Arrays]]`)

## Working with DSA Problems

**Primary language**: C++ (most solutions use this)

**Common data structures used**:
- `vector<int>`, `vector<vector<int>>` for arrays/matrices
- `TreeNode*` struct for binary trees
- `unordered_map`, `map` for hash tables
- `queue`, `stack` for traversal algorithms

**When adding new problems**:
1. Place in appropriate topic folder and difficulty subfolder (if applicable)
2. Use consistent naming: `N. Problem Name.md`
3. Include problem description, constraints, and solution
4. Add wikilink at the bottom referencing the parent topic

## HLD Content

`HLD/HLD.md` contains:
- System design patterns (Caching, Load Balancing, Sharding, etc.)
- Distributed systems concepts (CAP theorem, Consistency models)
- Service design examples (WhatsApp, URL shortener, Rate limiter)
- Interview strategy and estimation techniques

Organized as: Topic → Subtopics → Interview Questions

## Search Strategy

**Finding a specific problem**: Use Glob with pattern like `**/*Problem Name*.md`

**Finding problems by topic**: Navigate folder structure:
- Arrays: `DSA/1. Arrays/{1. Easy, 2. Medium, 3. Hard}/`
- Trees: `DSA/Binary Trees/` or `DSA/Binary Search Trees/`
- Graphs: `DSA/Graphs/`

**Finding code patterns**: Use Grep for specific algorithms/patterns:
- HashMap usage: `Grep -i "unordered_map" DSA/`
- Binary search template: `Grep "while.*left.*right" DSA/2. Binary Search/`
- Tree traversal: `Grep -i "preorder|inorder|postorder" DSA/Binary Trees/`

## Obsidian-Specific Features

- Files may contain wikilinks like `[[Topic Name]]`
- `.obsidian/` contains vault configuration (plugins, themes, workspace)
- Plugin: "remotely-save" enabled for cloud sync
- Theme: Catppuccin
