# OpenSpec: Hybrid Tiered Routing Evaluation Pipeline for Creative Video Workflows

## 📋 Overview

This specification defines an **omnipresent, non-intrusive evaluation system** that integrates seamlessly into creative video generation workflows. The system provides real-time feedback while maintaining creative flow, allowing artists to react to eval results and contribute qualitative observations without disrupting their creative process.

## 🎯 Core Principles

1. **Omnipresent**: Evaluations happen automatically at the node level, replacing existing evaluation patterns rather than adding extra nodes
2. **Non-Intrusive**: Collapsible feedback panels that don't interrupt creative flow
3. **Real-Time**: Immediate feedback available as generations complete
4. **Actionable**: Artists can dismiss or act on eval feedback in real-time
5. **Traceable**: All evaluations tied to specific nodes, not just end products
6. **Contributable**: Easy-to-add qualitative notes from creatives

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Node-Based Creative Canvas                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   Input      │───▶│  Generation  │───▶│  Output      │          │
│  │   Node       │    │   Node       │    │   Node       │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│         │                  │                  │                      │
│         ▼                  ▼                  ▼                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │ Eval Overlay │    │ Eval Overlay │    │ Eval Overlay │          │
│  │ (Collapsible)│    │ (Collapsible)│    │ (Collapsible) │         │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Deterministic Layer (100%): Runs on every node execution   │   │
│  │  • Schema validation                                         │   │
│  │  • Latency checks                                            │   │
│  │  • Keyword filtering                                         │   │
│  │  • Structural integrity                                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Stochastic Layer (5-10%): VLM-as-a-Judge sampling           │   │
│  │  • Deep reasoning evaluation                                 │   │
│  │  • Quality scoring                                            │   │
│  │  • Bias detection                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## 📊 BDD Scenarios

### Scenario 1: Real-Time Feedback Display

**Given** a video generation node completes execution  
**When** the deterministic evaluation passes  
**Then** a collapsible feedback panel appears on the node showing:
- Quality score (if applicable)
- Latency metrics
- Any warnings or errors detected
- Quick action buttons (dismiss, investigate, flag)

**And When** the user clicks the feedback panel header  
**Then** the panel expands to show detailed metrics and suggestions

**And When** the user clicks outside the panel  
**Then** the panel collapses automatically after 3 seconds of inactivity

---

### Scenario 2: Reacting to Eval Feedback

**Given** a node displays eval feedback indicating low quality score  
**When** the creative reviews the feedback  
**Then** they can:
- **Dismiss**: Mark as false positive (e.g., artistic choice, not an error)
- **Act**: Adjust parameters and regenerate
- **Flag**: Report to maintainers for model improvement
- **Ignore**: Continue workflow without action

**And When** the creative dismisses feedback  
**Then** the node logs the dismissal reason and continues normally

**And When** the creative acts on feedback  
**Then** the system suggests parameter adjustments based on common patterns

---

### Scenario 3: Contributing Qualitative Feedback

**Given** a creative has completed a generation  
**When** they want to add qualitative notes  
**Then** they can click an "Add Note" button on any node in the workflow

**And When** they type a note (e.g., "Great motion but lighting was too harsh")  
**Then** the note is attached to that specific node's trace data

**And When** they save the workflow  
**Then** all qualitative notes are persisted with the trace metadata

**And When** other creatives view the same workflow  
**Then** they can see the qualitative notes and learn from previous iterations

---

### Scenario 4: Node-Level Tracing

**Given** a multi-node generation pipeline  
**When** each node completes  
**Then** tracing data is tied to that specific node, not just the final output

**And When** the creative hovers over a node  
**Then** they see trace information for that node including:
- Execution time (separate from queue waiting)
- Deterministic check results
- VLM evaluation status (if triggered)
- Associated qualitative notes

---

### Scenario 5: Queue vs. Live Generation Time Separation

**Given** a workflow in the queue  
**When** nodes are waiting to execute  
**Then** the system tracks queue waiting time separately

**And When** a node starts executing  
**Then** live generation time is tracked independently

**And When** eval feedback is displayed  
**Then** it shows both times clearly:
- "Queue: 45s | Generation: 12s"
- This helps identify bottlenecks in the pipeline

---

### Scenario 6: Omnipresent Node Integration

**Given** a standard generation node (e.g., KSampler, Image Load)  
**When** the system is active  
**Then** evaluations happen automatically without requiring extra nodes

**And When** the creative wants to disable evals for a specific node  
**Then** they can toggle "Disable Evals" on that node

**And When** the creative wants to increase sampling rate  
**Then** they can adjust the node's eval settings in its properties

---

### Scenario 7: Collapsible Non-Intrusive Design

**Given** a complex workflow with many nodes  
**When** evaluations are active  
**Then** feedback panels default to collapsed state

**And When** a panel is expanded  
**Then** it only takes up minimal space (max 20% of node height)

**And When** the creative is actively editing parameters  
**Then** eval panels auto-collapse to prevent visual clutter

---

## 🎨 UI/UX Specifications

### Feedback Panel Design

```
┌─────────────────────────────────────────────┐
│ [⚡ 8.2/10] Quality Score                    │
│ ─────────────────────────────────────────── │
│ ⏱️ Queue: 45s | Gen: 12s                    │
│ ✅ Schema Valid | ⚠️ Latency Warning         │
│                                             │
│ [Dismiss] [Investigate] [Add Note]          │
└─────────────────────────────────────────────┘
```

### Collapsed State (Default)

```
┌─────────────────────────────────────────────┐
│ [⚡ 8.2/10] Quality Score                    │
└─────────────────────────────────────────────┘
```

### Expanded State

```
┌─────────────────────────────────────────────┐
│ [⚡ 8.2/10] Quality Score                    │
│ ─────────────────────────────────────────── │
│ Deterministic Checks:                       │
│   ✅ Schema Valid                           │
│   ✅ JSON Structure                         │
│   ⚠️ Latency Warning (15s > 10s threshold) │
│                                             │
│ VLM Evaluation (Triggered):                 │
│   Reasoning: Strong                         │
│   Accuracy: High                            │
│                                             │
│ Notes:                                      │
│   - "Great motion but lighting was too harsh"│
│                                             │
│ Actions:                                    │
│   [Dismiss] [Investigate] [Add Note]        │
└─────────────────────────────────────────────┘
```

## 🔧 Technical Implementation

### Node Integration Strategy

Instead of adding extra eval nodes, the system:

1. **Wraps existing nodes** with evaluation logic
2. **Hooks into node execution** lifecycle
3. **Attaches overlays** to node outputs
4. **Persists data** in node metadata

### Trace Data Structure

```json
{
  "node_id": "k_sampler_001",
  "execution_time_ms": 12500,
  "queue_wait_time_ms": 45000,
  "deterministic_checks": {
    "schema_valid": true,
    "latency_ok": false,
    "keyword_filter": true
  },
  "vlm_evaluation": {
    "triggered": true,
    "score": 8.2,
    "critique": "Strong reasoning with minor coherence issues"
  },
  "qualitative_notes": [
    {
      "author": "creative_user",
      "timestamp": "2024-01-15T14:30:00Z",
      "note": "Great motion but lighting was too harsh"
    }
  ],
  "actions_taken": [
    {
      "action": "dismissed",
      "reason": "artistic choice",
      "timestamp": "2024-01-15T14:32:00Z"
    }
  ]
}
```

## 📈 Metrics & Observability

### Real-Time Metrics Displayed

- Quality scores (from VLM when triggered)
- Deterministic check pass/fail status
- Queue vs. generation time breakdown
- Warning/error counts
- Sampling rate indicator

### Long-Term Analytics

- Model performance trends
- Common failure patterns
- Creative feedback aggregation
- Node optimization suggestions

## 🚀 Getting Started

1. Install the custom node
2. Enable evals in ComfyUI settings
3. Start generating - evals work automatically!
4. Click feedback panels to expand/collapse
5. Add notes as you iterate on your workflow

## 🔮 Future Enhancements

- AI-powered parameter suggestions based on eval patterns
- Collaborative note sharing between creatives
- Automated workflow optimization recommendations
- Integration with version control for trace data
- Real-time collaboration features
