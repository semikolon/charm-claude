# Claude Code UI/UX Research - Complete Analysis

This document compiles comprehensive research on Claude Code's current UI/UX patterns, behaviors, and features to inform the design of charm-claude.

## 1. Streaming Text Behavior - CORRECTED

### Text Display Patterns
- **Line Buffering**: Claude Code uses line buffering, NOT character-by-character streaming
- **Line-by-Line Display**: Both Claudia and Claude Code Chat extension stream line-by-line  
- **Buffered Output**: Text appears in complete lines as they're processed, not individual characters

### Visual Indicators
- **Status Spinner**: Rotating character spinner `| / – \` using `ora` npm package
- **Status Words**: Gerund-style status text (e.g., "Mulling...", "Thinking...")
- **No Progress Bars**: Progress bars are NOT part of default UI (feature request exists but not implemented)

### Animation & Transitions
- **Minimal Animation**: Only spinner rotations and status transitions
- **Fade-in**: Accelerated initial character streaming creates fade-in effect
- **Terminal Native**: Uses ANSI escape codes, no heavy rendering libraries
- **Libraries**: `ansi-escapes`, `chalk` for lightweight terminal control

## 2. Permission Handling System

### Permission Request Flow
```
> ⚙️ Running tool: Bash("npm run build")
Do you want to allow this? (y/n) [y]
```

### UI Elements
- **Gear icon (⚙️)** prefix for tool usage
- **Tool name and command** shown in quotes
- **Clear question**: "Do you want to allow this?"
- **Response options**: (y/n)
- **Default choice**: shown in brackets [y]

### Keyboard Controls
- **`y/Y`**: Approve
- **`n/N`**: Deny  
- **`Enter`**: Accept default (usually approve)
- **`Ctrl+C`**: Cancel/deny

### Permission Modes
- **`default`**: Standard prompting behavior
- **`acceptEdits`**: Auto-accepts file edit permissions
- **`plan`**: Analysis only, no execution
- **`bypassPermissions`**: Skips all prompts (--dangerously-skip-permissions)

### Tool Permission Tiers
- **Read-only**: No approval needed (Read, LS, Grep)
- **Bash Commands**: Requires approval per command
- **File Modification**: Requires approval (Edit, Write)

## 3. Thinking Display Feature

### Extended Thinking Mode
- **Indicator**: "🧠 thinking" or "Thinking" with timer
- **Duration**: Variable (seconds to minutes) based on complexity
- **Expandable Sections**: Click to view detailed reasoning
- **Content**: Step-by-step thought process summary

### When Thinking Appears
- Complex problem-solving tasks
- Detailed analysis requests
- Multi-step technical problems
- Mathematical/logical reasoning

### Technical Implementation
- Uses Claude's Extended Thinking API capability
- Returns thinking blocks + text content blocks
- Summarized thinking for safety (Claude 4) vs full thinking (Claude 3.7)
- Stream-like delivery as thinking develops

## 4. Statusline Feature - CORRECTED

### Fully Customizable Statusline System
- **Location**: Bottom of terminal UI (auto-hides when viewing extended output with Ctrl+R)
- **Command**: `/statusline` for interactive setup helper
- **Completely Customizable**: Not built-in static - fully user-configurable via scripts
- **Updates**: Max every 300ms when conversation updates

### Technical Configuration
```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 0
  }
}
```

### JSON Context Data Provided
```json
{
  "hook_event_name": "Status",
  "session_id": "abc123...",
  "transcript_path": "/path/to/transcript.json",
  "cwd": "/current/working/directory",
  "model": {
    "id": "claude-opus-4-1",
    "display_name": "Opus"
  },
  "workspace": {
    "current_dir": "/current/working/directory",
    "project_dir": "/original/project/directory"
  }
}
```

### Visual Examples
```
📁 /Users/user/project | 🌿 main | 🤖 Opus 4.1
```

### Community Tools
- **ccstatusline**: Advanced TUI configuration tool
- **Multi-line support**: Up to 3 independent status lines
- **Rich data**: Git status, token usage, session duration, context usage

## 5. Overall UI Philosophy

### Terminal-Native Approach
- **Clean Interface**: Professional command-line aesthetic
- **Minimal Chrome**: Focus on content over UI elements
- **ANSI Compatibility**: Works across terminal types
- **Performance First**: Lightweight rendering approach

### Conversation Flow
- **Inline Integration**: All interactions within conversation stream
- **Contextual Prompts**: Permissions appear at point of need
- **Seamless Continuation**: Actions complete and conversation resumes
- **Status Transparency**: Clear indicators for all system states

### Color & Typography
- **Minimal Color Usage**: Functional color coding only
- **Standard Terminal**: Works with user's terminal color scheme
- **Unicode Support**: Emoji and special characters for visual hierarchy
- **Readable Typography**: Standard terminal fonts and spacing

## 6. Key Technical Libraries

### Current Stack (Node.js)
- **`ora`**: Status spinners and activity indicators
- **`ansi-escapes`**: Terminal cursor control and positioning
- **`chalk`**: Text colorization and styling
- **Standard streams**: stdin/stdout for terminal interaction

### Architecture Patterns
- **Streaming JSON API**: Real-time response processing
- **Event-driven UI**: Reactive updates to user actions
- **Minimal Dependencies**: Terminal-focused, lightweight approach
- **Cross-platform**: Consistent behavior across operating systems

## 7. Performance Characteristics

### Streaming Performance
- **Character-level streaming**: Immediate user feedback
- **Chunked code blocks**: Optimized for readability
- **Minimal latency**: Direct terminal output, no rendering pipeline
- **Scroll handling**: Terminal native scrolling behavior

### Resource Usage
- **Low memory**: Minimal UI state retention
- **CPU efficient**: ANSI codes vs heavy rendering
- **Terminal native**: Leverages terminal's built-in capabilities
- **Responsive**: Immediate response to user input

---

## Design Implications for charm-claude

Based on this research, charm-claude should:

1. **Mirror Exact Behavior**: Character streaming for text, chunked for code
2. **Preserve Keyboard UX**: Identical permission prompts and shortcuts  
3. **Enhance Visual Polish**: Smooth animations, better typography, colors
4. **Maintain Performance**: 60fps target with Go's superior performance
5. **Extend Statusline**: Enhanced contextual information and formatting
6. **Respect Terminal Nature**: Stay true to CLI/terminal aesthetics

The goal is to create "Claude Code, but smoother, faster, and more beautiful" while maintaining 100% UX compatibility.