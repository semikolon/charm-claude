# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**charm-claude** is a high-performance streaming TUI wrapper for Claude Code built with Go and the Charm.sh ecosystem. The project transforms Claude Code's line-buffered CLI experience into a gorgeous, real-time streaming TUI with Crush-inspired visual polish and 60fps performance.

**Mission:** "Claude Code, but smoother, faster, and more beautiful"

**Core Architecture (Expert-Validated):**
```
claude-code subprocess → I/O Kernel → Domain Events → Bubbletea TUI
                      (isolated)   (stable API)   (adaptive rendering)
```

The architecture uses an I/O Kernel pattern for resilient subprocess management and an Adaptive Tick System for responsive, not constant, rendering.

## Development Commands

This project follows TDD principles with comprehensive testing. Intended Go development workflow:

```bash
# Initialize Go module (when starting implementation)
go mod init github.com/fredrikbranstrom/charm-claude

# Development workflow
go run cmd/charm-claude/main.go                    # Run the TUI application
go build -o charm-claude cmd/charm-claude/main.go # Build binary
go test ./...                                     # Run all tests
go test ./pkg/kernel -v                          # Run specific package tests
go test -bench=. ./pkg/ui                        # Performance benchmarks

# Testing with Claude Code integration
claude-code -p "test prompt" --output-format stream-json  # Test stream-json output

# Performance profiling (built-in support planned)
charm-claude --show-performance  # Display performance metrics
CHARM_PROFILE=true charm-claude  # Enable profiling server
```

## Core Architecture (Expert-Enhanced)

### Technology Stack
- **Language:** Go (superior performance, cross-platform)
- **TUI Framework:** Bubbletea v2 (event-driven MVU architecture)
- **Styling:** Lipgloss v2 (gradients, semi-transparent effects via color blending)
- **Components:** Bubbles v2 (spinners, viewports, progress bars)
- **Enhanced Libraries:** Glamour (cached markdown rendering), Huh (enhanced modals), Harmonica (spring animations)
- **JSON Parsing:** `json.Decoder` with `json.RawMessage` for forward compatibility

### Architectural Patterns (GPT-5 & Gemini 2.5 Pro Validated)

#### 1. I/O Kernel Pattern (Resilience)
```go
pkg/kernel/
├── io_kernel.go      // Isolated subprocess management
├── process_manager.go // Start/stop/restart with context.Context
├── stream_reader.go   // JSON parsing with backpressure protection
└── kernel_test.go     // Comprehensive fault injection testing
```

**Purpose:** Complete isolation of claude-code subprocess interaction. Handles crashes, restarts, and malformed JSON without affecting the UI.

#### 2. Domain Event System (Stability)
```go
pkg/events/
├── domain_events.go  // Event type definitions
├── decoder.go        // JSON → Event conversion with json.RawMessage
├── fixtures.go       // Test fixtures for all claude-code event types
└── contract_test.go  // Schema validation preventing breaking changes
```

**Purpose:** Stable API between I/O and UI layers. Forward-compatible parsing protects against claude-code evolution.

#### 3. Component-Based UI (Maintainability)
```go
pkg/ui/
├── app.go               // Root Bubbletea model (composition, not monolith)
├── text_renderer.go     // Streaming text with cached Glamour
├── tool_component.go    // Self-contained tool visualization
├── permission_modal.go  // Huh-based modal dialogs
├── statusline.go        // Rich contextual information
└── animation_scheduler.go // On-demand animation ticks
```

**Purpose:** Each UI area is an independent `tea.Model` that can be developed and tested in isolation.

## Implementation Strategy (Expert-Guided)

### Performance Architecture
- **Adaptive Tick System:** No global 60fps ticker. Components request animation ticks only when actively animating
- **Event Coalescing:** 8-16ms batching of ContentChunk events reduces Update() calls dramatically  
- **Aggressive Caching:** Pre-render Glamour markdown and Lipgloss styled content, never in View()
- **Localized Updates:** Only re-render changed components, not entire screen

### Critical Command Pattern
```bash
claude-code \
  -p "Your prompt" \
  --output-format stream-json \        # Comprehensive event streaming
  --dangerously-skip-permissions \     # Auto-approve (optional)
  --allowedTools "Read,Write"          # Pre-approved tools
```

### Expert-Validated Performance Targets
- **Responsiveness:** <16ms event processing during animations
- **CPU Efficiency:** <5% idle, <20% during heavy streaming
- **Memory Management:** <50MB for 8-hour sessions
- **Cross-Platform:** iTerm2, Alacritty, Windows Terminal support

## Current Project Structure

```
~/charm-claude/
├── README.md                           # Project overview and features
├── EXPERT_ENHANCED_MASTER_PLAN.md      # GPT-5 & Gemini 2.5 Pro validated implementation plan
├── CLAUDE_CODE_UI_RESEARCH.md          # Comprehensive CC behavior analysis  
├── TECHNICAL_REFERENCE.md              # Code patterns and Crush CLI research
├── CHARM_CLAUDE_IMPLEMENTATION_PLAN.md # Original implementation plan
├── RESEARCH_SESSION_SUMMARY.md         # Research findings summary
└── .claude/settings.local.json         # Claude Code local settings
```

## Development Phase Strategy

### Current Status: **Planning Complete** ✅
All architectural decisions validated by AI experts. Ready for TDD implementation.

### Implementation Approach: **Vertical Feature Slices**
- **Week 1:** Steel Thread (subprocess → screen pipeline validation)
- **Week 2:** Text Rendering + Tool Visualization (parallel development)
- **Week 3:** Permission System + Enhanced Statusline (parallel development)
- **Week 4:** Visual Polish + Session Management (parallel development)
- **Week 5:** Integration + Cross-platform validation

### Expert-Recommended Development Patterns
- **Test-Driven Development:** All components developed test-first
- **Component Isolation:** Each UI element as independent `tea.Model`
- **Performance Budgets:** Auto-disable heavy effects if thresholds exceeded
- **Fault-Tolerant Design:** Graceful degradation for all error conditions

## Claude Code Behavioral Compatibility

### Streaming Behavior (Research-Validated)
- **Line Buffering:** Claude Code uses line-by-line display, not character-by-character
- **Tool Execution:** Inline within conversation flow with status indicators
- **Permission Handling:** Modal prompts with exact keyboard shortcuts (y/n/Enter/Ctrl+C)
- **Statusline System:** Fully customizable via scripts, auto-hides during extended output

### Enhanced Features (Crush-Inspired)
- **Flux Animations:** Random character gradients during tool loading
- **Semi-Transparent Modals:** Color blending for purple modal backgrounds  
- **Spring Physics:** Smooth state transitions using Harmonica
- **Rich Statusline Defaults:** Model, git branch, performance metrics, session info

## Go-Specific Implementation Notes

### Required Libraries
```go
// Core Charm ecosystem
github.com/charmbracelet/bubbletea/v2
github.com/charmbracelet/lipgloss/v2  
github.com/charmbracelet/bubbles/v2
github.com/charmbracelet/glamour     // Cached markdown rendering
github.com/charmbracelet/huh         // Enhanced modal dialogs
github.com/charmbracelet/harmonica   // Spring animations
github.com/charmbracelet/log         // Structured logging (to file)

// Go standard library optimization
encoding/json          // Use json.RawMessage for forward compatibility
context               // Proper lifecycle management throughout
go-runewidth          // Unicode-aware text width calculations
```

### Critical Performance Patterns
- **Event-Driven Rendering:** Never use constant tickers, only on-demand animation ticks
- **Structured Logging:** Use `slog` to file, never corrupt stdout with debug output
- **Context Cancellation:** Proper cleanup of all goroutines and subprocesses
- **Channel Buffering:** Protect UI loop from I/O bursts with appropriate buffer sizes

## Key References & Validation

### Expert Review Sources
- **GPT-5 Architectural Review:** Focus on performance optimization and risk mitigation
- **Gemini 2.5 Pro Strategic Analysis:** Emphasis on resilient architecture and testing strategy
- **Bubbletea Performance Research:** Community best practices for high-performance TUIs

### Research Foundation
- **Claude Code Behavioral Analysis:** Comprehensive UI/UX pattern documentation
- **Crush CLI Visual Research:** Detailed analysis of glamorous terminal aesthetics
- **Charm Ecosystem Catalog:** Complete library capabilities and integration patterns