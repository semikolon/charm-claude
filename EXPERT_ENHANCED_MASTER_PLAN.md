# Expert-Enhanced Master Implementation Plan
*charm-claude: "Claude Code, but smoother, faster, and more beautiful"*

**Strategic Input From:** GPT-5 & Gemini 2.5 Pro  
**Plan Date:** August 2025  
**Target:** Go-based streaming TUI with 60fps performance and Crush-inspired visual polish

---

## Executive Summary

This plan incorporates expert architectural guidance to build a resilient, high-performance streaming TUI that replicates Claude Code's exact behavior while adding sophisticated visual enhancements. Key innovations include the I/O Kernel pattern for subprocess resilience, Adaptive Tick System for responsive rendering, and vertical feature slices for optimal parallel development.

## Critical Expert Insights Applied

### GPT-5's Strategic Contributions:
- **Vertical Slice Approach**: Early risk validation through end-to-end "steel thread"
- **Domain Event Abstraction**: Stable interface between I/O and UI layers
- **On-Demand Animation Scheduler**: Avoid constant 60fps ticker overhead
- **Aggressive Caching Strategy**: Pre-render Glamour/Lipgloss content
- **Event Coalescing**: 8-16ms batching to reduce Update() calls

### Gemini 2.5 Pro's Architectural Contributions:
- **I/O Kernel Pattern**: Isolated subprocess management for resilience
- **Adaptive Tick System**: Event-driven rendering, not constant frame rate
- **Component-Based Architecture**: Prevent monolithic model anti-pattern
- **3-Tier Testing Strategy**: Unit, Model behavior, Visual golden tests
- **Fault-Tolerant Design**: Graceful handling of claude-code evolution

## Technical Architecture

### Core Design Patterns

#### I/O Kernel Pattern
```
claude-code subprocess → I/O Kernel → Domain Events → Bubbletea App
                      (isolated)   (stable API)   (event-driven)
```

**Benefits:**
- Fault isolation: subprocess crashes don't kill TUI
- Schema evolution: forward-compatible JSON parsing
- Backpressure management: channel buffering protects UI loop

#### Adaptive Animation System
```
Component Animation Request → Animation Scheduler → Conditional Ticker → Localized Updates
                           (registry)           (only when needed)   (minimal re-render)
```

**Performance Strategy:**
- No global 60fps ticker
- Animations request ticks only when active
- Localized re-rendering of changed components
- Aggressive caching of static styled content

### Technology Stack

**Core Framework:**
- **Bubbletea**: TUI framework with event-driven rendering
- **Lipgloss**: Advanced styling, gradients, semi-transparent effects
- **Bubbles**: Pre-built components (spinners, viewports, etc.)

**Enhanced Capabilities:**
- **Glamour**: Markdown rendering with caching layer
- **Huh**: Enhanced modal dialogs for permissions
- **Harmonica**: Physics-based spring animations
- **Log**: Structured logging to file (not stdout)

**Architecture Utilities:**
- **json.RawMessage**: Forward-compatible parsing
- **context.Context**: Graceful lifecycle management
- **go-runewidth**: Proper Unicode width calculations

## Implementation Plan

### Phase 1: Steel Thread Foundation (Week 1)
*"Get one line from claude-code onto the screen"*

#### 1A: I/O Kernel (Days 1-3)
**Purpose:** Isolated subprocess management with resilience

**Deliverables:**
```go
pkg/kernel/io_kernel.go      // Process lifecycle management
pkg/kernel/process_manager.go // Start/stop/restart with context
pkg/kernel/stream_reader.go   // JSON-line parsing with backpressure
pkg/kernel/kernel_test.go     // Error scenario coverage
```

**Success Criteria:**
- ✅ Spawn `claude-code --output-format stream-json`
- ✅ Handle subprocess crashes gracefully
- ✅ Parse malformed JSON without application crash
- ✅ Backpressure protection via buffered channels

#### 1B: Domain Event System (Days 1-3)
**Purpose:** Stable abstraction between I/O and UI

**Deliverables:**
```go
pkg/events/domain_events.go   // Event type definitions
pkg/events/decoder.go         // JSON → Event transformation
pkg/events/fixtures.go        // Comprehensive test fixtures
pkg/events/contract_test.go   // Schema validation tests
```

**Event Types:**
```go
type ContentChunkEvent struct { Text string }
type ToolStartEvent struct { ToolName string, Input json.RawMessage }
type PermissionRequestEvent struct { Tool, Message string, Options []string }
type ProcessErrorEvent struct { Error error }
```

**Success Criteria:**
- ✅ Forward-compatible JSON parsing
- ✅ Event coalescing (8-16ms batches for ContentChunk)
- ✅ Comprehensive test fixtures for all claude-code events
- ✅ Contract tests preventing breaking changes

#### 1C: Minimal TUI Shell (Days 2-5)
**Purpose:** Basic Bubbletea integration with event-driven rendering

**Deliverables:**
```go
cmd/charm-claude/main.go      // Application entry point
pkg/ui/app.go                 // Root Bubbletea model
pkg/ui/renderer.go            // Basic text viewport
pkg/ui/app_test.go            // Model behavior testing
```

**Success Criteria:**
- ✅ **Critical Steel Thread**: Complete subprocess → screen pipeline
- ✅ Event-driven rendering (no constant ticker)
- ✅ Basic viewport scrolling
- ✅ Graceful shutdown with context cancellation

### Phase 2: Vertical Feature Slices (Week 2-3)
*Parallel development of core features*

#### Feature Slice A: Enhanced Text Rendering (Week 2)
**Purpose:** Line streaming with animations and markdown support

**Deliverables:**
```go
pkg/ui/text_renderer.go       // Line-by-line streaming with fade-in
pkg/ui/markdown_cache.go      // Glamour rendering cache system
pkg/ui/fade_animations.go     // On-demand fade effects
pkg/ui/text_test.go           // Rendering behavior tests
```

**Animation Strategy:**
- On-demand animation tickers (start only when fading)
- Cached Glamour rendering (never in View() method)
- Line-based animations (individual line fade-ins)
- Performance budget: <5% CPU during animations

#### Feature Slice B: Tool Visualization (Week 2)
**Purpose:** Crush-inspired tool execution visualization

**Deliverables:**
```go
pkg/ui/tool_component.go      // Self-contained tool display component
pkg/ui/flux_animations.go     // Random character gradient effects
pkg/ui/tool_indicators.go     // Status badges and progress display
pkg/ui/tool_test.go           // Component behavior testing
```

**Visual Effects:**
- **Flux Animation**: Random characters with shifting gradients during loading
- **Tool Status Badges**: Color-coded execution states (⚡ running, ✅ complete)
- **Spring Transitions**: Harmonica physics for smooth state changes
- **Component Isolation**: Independent tea.Model for parallel development

### Phase 3: Interactive & Polish Layers (Week 3-4)

#### Feature Slice C: Permission System (Week 3)
**Purpose:** Claude Code compatible permission handling with enhanced UI

**Deliverables:**
```go
pkg/ui/permission_modal.go    // Huh-based modal dialogs
pkg/ui/modal_overlay.go       // Semi-transparent overlay system
pkg/ui/keyboard_handler.go    // CC-compatible key bindings
pkg/ui/permission_test.go     // Interaction flow testing
```

**Implementation:**
- **Exact CC Compatibility**: Same keyboard shortcuts (y/n/Enter/Ctrl+C)
- **Enhanced Visual**: Semi-transparent purple modal backgrounds
- **Component Architecture**: Modal as independent tea.Model
- **State Management**: Permission memory per session

#### Feature Slice D: Enhanced Statusline (Week 4)
**Purpose:** Rich contextual information with Claude Code compatibility

**Deliverables:**
```go
pkg/ui/statusline.go          // Rich contextual information display
pkg/ui/context_collector.go   // Git, performance, session data collection
pkg/ui/adaptive_layout.go     // Auto-hide and responsive behavior
pkg/ui/statusline_test.go     // Layout and data validation tests
```

**Features:**
- **Rich Defaults**: Model name, git branch, session duration, token count
- **Auto-Hide Behavior**: Ctrl+R compatibility like Claude Code
- **Performance Metrics**: Optional tokens/sec, memory usage display
- **Customizable**: Script-based like CC but with beautiful defaults

### Phase 4: Performance & Session Management (Week 4-5)

#### Feature Slice E: Visual Theme System (Week 4)
**Purpose:** Crush-inspired visual polish with performance optimization

**Deliverables:**
```go
pkg/ui/themes.go              // Crush-inspired color schemes
pkg/ui/gradient_effects.go    // Lipgloss gradient system
pkg/ui/animation_scheduler.go // Global animation coordination
pkg/ui/theme_test.go          // Visual consistency testing
```

**Performance-First Effects:**
- **Animation Registry**: Components register/unregister for ticks
- **Gradient Caching**: Pre-compute Lipgloss gradient strings
- **Performance Budgets**: Auto-disable heavy effects if CPU >5%
- **Semi-Transparent Modals**: Color blending for universal compatibility

#### Feature Slice F: Session Persistence (Week 5)
**Purpose:** Session save/resume with conversation history

**Deliverables:**
```go
pkg/session/storage.go        // JSONL-based session event logs
pkg/session/resume.go         // --continue/--resume flag support
pkg/session/history.go        // Conversation history management
pkg/session/session_test.go   // Persistence behavior testing
```

**Storage Strategy:**
- **Start Simple**: JSONL event logs (GPT-5 recommendation)
- **Domain Events**: Store events, not rendered UI state
- **Future Migration**: SQLite option for advanced querying
- **CC Compatibility**: Support all Claude Code session flags

### Phase 5: Integration & Production (Week 5-6)

#### Comprehensive Testing & Optimization
**Purpose:** Production-ready validation and cross-platform support

**Deliverables:**
```go
tests/integration_test.go     // End-to-end with real claude-code
tests/performance_test.go     // 60fps validation benchmarks
tests/golden_test.go          // Visual regression testing
build/cross_platform.go      // Multi-OS build system
```

**3-Tier Testing Strategy:**
1. **Unit Tests**: I/O Kernel, Event parsing, Component logic
2. **Model Tests**: Bubbletea Update/View behavior validation
3. **Golden Tests**: Terminal output snapshots for regression detection

## Performance Targets & Validation

### Expert-Validated Metrics:
- **Responsiveness**: <16ms event processing during animations
- **CPU Usage**: <5% idle, <20% during heavy streaming
- **Memory Efficiency**: <50MB for 8-hour sessions
- **Cross-Platform**: iTerm2, Alacritty, Windows Terminal support

### Animation Performance Strategy:
- **No Global Ticker**: Avoid constant 60fps rendering
- **On-Demand Animation**: Start ticks only when effects are active
- **Localized Updates**: Re-render only changed components
- **Cached Rendering**: Pre-compute styled content, avoid View() overhead

## Risk Assessment & Mitigation

### Technical Risks (Priority Order):

1. **Performance Degradation from Visual Effects**
   - **Mitigation**: Adaptive animation system, performance budgets, feature flags
   - **Validation**: Continuous performance benchmarks in CI

2. **Subprocess Management Complexity**
   - **Mitigation**: I/O Kernel pattern with isolated error handling
   - **Validation**: Comprehensive fault injection testing

3. **State Management Complexity**
   - **Mitigation**: Component-based architecture, domain event abstraction
   - **Validation**: Model behavior testing for each component

4. **Claude Code Schema Evolution**
   - **Mitigation**: Forward-compatible JSON parsing, contract tests
   - **Validation**: Fixture-based testing with version compatibility

## Parallel Work Strategy

### Week 1: Foundation (3 Parallel Streams)
- **Subagent A**: I/O Kernel development
- **Subagent B**: Domain Event system
- **Subagent C**: TUI shell integration
- **Integration**: Days 4-5 steel thread validation

### Week 2: Feature Development (2 Parallel Streams)
- **Subagent A**: Text rendering with animations
- **Subagent B**: Tool visualization components
- **Integration**: Component composition testing

### Week 3-4: Polish & Interaction (2 Parallel Streams)
- **Subagent A**: Permission system and modals
- **Subagent B**: Statusline and theme system
- **Integration**: Full feature integration testing

### Week 5-6: Production Readiness
- **Combined Team**: Integration testing, performance validation, cross-platform builds

## Quality Assurance Strategy

### Testing Approach:
- **TDD Throughout**: All components developed test-first
- **Contract Testing**: Domain event schema validation
- **Performance Testing**: Continuous benchmarking
- **Visual Testing**: Golden file regression detection

### CI/CD Pipeline:
- **Unit Tests**: Fast feedback on component changes
- **Integration Tests**: Real claude-code subprocess validation
- **Performance Gates**: Fail builds on metric regressions
- **Cross-Platform**: Linux, macOS, Windows validation

## Success Criteria

### MVP Milestone (End Week 3):
- ✅ Complete Claude Code behavioral replication
- ✅ Line streaming with smooth fade-in animations
- ✅ Tool execution with flux-style loading effects
- ✅ Enhanced permission dialogs with semi-transparent backgrounds
- ✅ Rich statusline with contextual information

### Production Milestone (End Week 6):
- ✅ 60fps responsiveness during animations
- ✅ Cross-platform compatibility validation
- ✅ Session persistence and resume capability
- ✅ Comprehensive test coverage (>90%)
- ✅ Performance targets achieved and validated

---

## Technical Implementation Notes

### Go-Specific Optimizations:
- **context.Context**: Proper lifecycle management throughout
- **Structured Logging**: slog to file, never stdout corruption
- **Unicode Handling**: go-runewidth for accurate text layout
- **Memory Management**: Ring buffers for long session history
- **Concurrency**: Channel-based event flow, minimal mutex usage

### Terminal Compatibility:
- **Color Depth Detection**: Adaptive color schemes based on terminal capability
- **ANSI Optimization**: Minimize escape code generation
- **Fallback Modes**: Graceful degradation for limited terminals
- **Performance Detection**: Auto-disable heavy effects on slower systems

### Development Tooling:
- **pprof Integration**: Performance profiling built-in
- **Feature Flags**: Runtime toggles for experimental features
- **Debug Mode**: Comprehensive logging for development
- **Metrics Collection**: Optional telemetry for optimization

---

*This plan represents the synthesis of expert architectural guidance with practical implementation strategy, designed for parallel development while maintaining high quality and performance standards.*