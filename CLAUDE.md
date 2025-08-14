# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**charm-claude** is a streaming TUI wrapper for Claude Code built with Go and the Charm.sh ecosystem (Bubbletea, Lipgloss, Bubbles). The project transforms Claude Code's buffered CLI experience into a real-time, beautiful terminal interface.

**Key Architecture Concept:**
```
claude-code --output-format stream-json → JSON Parser → Bubbletea TUI
```

The core insight is that Claude Code's `--output-format stream-json` flag provides comprehensive event streaming including token streaming, tool execution, permissions, and progress indicators.

## Development Commands

Since this is a research/planning project without a build system yet, these are the intended commands for the Go implementation:

```bash
# Initialize Go module (when starting implementation)
go mod init github.com/user/charm-claude

# Development workflow
go run main.go                    # Run the TUI application
go build -o charm-claude         # Build binary
go test ./...                    # Run tests

# Testing with Claude Code integration
claude-code -p "test prompt" --output-format stream-json  # Test stream-json output
```

## Core Architecture

### Technology Stack
- **Language:** Go (for performance and cross-platform compatibility)
- **TUI Framework:** Bubbletea (Charm.sh ecosystem)
- **Styling:** Lipgloss (Charm design system)
- **JSON Parsing:** Standard library `json.Decoder` for JSONL events

### Key Components

1. **Process Management (`ClaudeProcess`)**
   - Spawns `claude-code` subprocess with `--output-format stream-json`
   - Manages stdout/stderr pipes for event streaming
   - Handles process lifecycle and cancellation

2. **Event System (`StreamEvent`)**
   - Parses JSONL events from Claude Code stream
   - Handles proven event types: `message_delta`, `tool_start`, `tool_output`, `permission_request`, `thinking`, `progress`
   - Event coalescing for 60fps performance (16ms batching)

3. **Bubbletea Model**
   - Mode-based UI: ChatMode, PermissionMode, ThinkingMode, ToolMode
   - Viewport for scrollable content
   - Interactive permission dialogs
   - Real-time progress indicators

4. **Session Management**
   - Persistent session storage in `~/.charm-claude/sessions/`
   - Support for `--continue` and `--resume` functionality
   - JSON-based session persistence

### Event Flow
1. User input triggers Claude Code subprocess
2. `stream-json` events parsed in real-time
3. Events converted to Bubbletea messages
4. UI updates with 60fps target performance
5. Interactive elements (permissions) handled via TUI

## Implementation Patterns

### Critical Command Pattern
```bash
claude-code \
  -p "Your prompt" \
  --output-format stream-json \        # THE KEY FLAG
  --dangerously-skip-permissions \     # Auto-approve (optional)
  --allowedTools "Read,Write"          # Pre-approved tools
```

### Performance Targets
- **16ms event processing** for 60fps UI updates
- **1000+ tokens/sec** throughput for streaming
- **<50MB memory** for 8-hour sessions  
- **<20% CPU** when actively streaming

## File Organization

```
~/charm-claude/
├── README.md                           # Project overview and status
├── CHARM_CLAUDE_IMPLEMENTATION_PLAN.md # Detailed implementation plan
├── RESEARCH_SESSION_SUMMARY.md         # Research findings and validation
├── TECHNICAL_REFERENCE.md              # Code patterns and implementation details
└── .claude/settings.local.json         # Claude Code local settings
```

## Research Foundation

This project is built on validated research from three independent implementations:

1. **Claude Code VS Code Extension** - Proves `stream-json` contains full TUI metadata
2. **Claudia Desktop App** - Demonstrates robust async streaming architecture  
3. **GPT-5 Strategic Analysis** - Validates performance and implementation approach

The `--output-format stream-json` flag provides comprehensive event streaming that makes this TUI implementation feasible.

## Development Guidelines

### Code Style
- Follow standard Go formatting (`gofmt`)
- Use Charm.sh design patterns and color palette
- Implement graceful error handling and degradation
- Target cross-platform compatibility

### Testing Strategy
- Unit tests for JSON event parsing
- Integration tests with real `claude-code` subprocess
- Performance tests for 60fps target validation
- UI tests for Bubbletea components

### Architecture Principles
- **Progressive Enhancement:** Works everywhere, beautiful where possible
- **Performance First:** 60fps target with smooth rendering
- **Terminal Native:** Integrates with existing workflows
- **Mobile Friendly:** Excellent SSH client experience

## Key References

- **VS Code Extension:** `github.com/andrepimenta/claude-code-chat` (event parsing patterns)
- **Claudia Desktop:** `github.com/getAsterisk/claudia` (process management)  
- **Charm Ecosystem:** `charm.sh` (TUI patterns and components)
- **Implementation Details:** See `TECHNICAL_REFERENCE.md` for code examples