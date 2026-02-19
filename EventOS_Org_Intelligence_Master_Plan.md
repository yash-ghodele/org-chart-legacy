# EventOS Org Intelligence Module: MASTER ARCHITECTURE PLAN

> **Date**: 2026-02-20
> **Status**: APPROVED & LOCKED 🔒
> **Version**: 1.1 (Detailed)

This document is the **immutable blueprint** for the **EventOS Org Intelligence Module**. It details every component, database schema, algorithm, and workflow required to build the system.

---

## 1. Core Objective

To transform the traditional "Org Chart" into a **Real-Time Operational Command Center** for student-led mega-events.
It visualizes **hierarchy**, tracks **resources (budget, volunteers)**, and highlights **operational risks** (bottlenecks, vacancies).

---

## 2. Technical Stack (Strict)

*   **Framework**: Next.js 15 (App Router)
*   **Language**: TypeScript (Strict Mode)
*   **Database**: Firebase Firestore (NoSQL)
*   **State Management**: Zustand
*   **Visualization**: React Flow + Dagre (Auto-layout)
*   **Styling**: Tailwind CSS + Shadcn UI
*   **Icons**: Lucide React

---

## 3. Database Schema (Firestore)

### 3.1 Collection: `organizations`
*One document per event organization.*

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Auto-generated ID |
| `name` | String | e.g. "InnoHack 2026 Core Team" |
| `eventId` | String | Link to parent EventOS Event ID |
| `createdBy` | String | User UID of creator |
| `createdAt` | Timestamp | Creation date |
| `settings` | Map | Config (`enableBudget`, `enableTasks`, `currency`) |
| `allowedUsers` | Array | List of UIDs with read access |
| `admins` | Array | List of UIDs with write access |

### 3.2 Sub-collection: `organizations/{orgId}/nodes`
*The structural units. Mixed types: Departments, Roles, Members.*

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `id` | String | Auto-generated ID | `node_123` |
| `type` | String | Enum: `'department'`, `'role'`, `'member'` | `'role'` |
| `label` | String | Display Name | "Technical Head" |
| `parentId` | String | ID of parent node (or `null` for Root) | `node_001` |
| `path` | String | **CRITICAL**: Hierarchical Path for querying | `ROOT/TECH/WEB` |
| `level` | Number | Depth in hierarchy (Root=0) | `2` |
| `order` | Number | Sort order among siblings | `1` |
| `assignedMemberId` | String | (Optional) Link to `members` collection | `mem_456` |
| `metadata` | Map | Operational Data | `{ budget: 5000, taskCount: 12 }` |
| `attributes` | Map | Visual properties | `{ color: "#FF0000", isVacant: false }` |

### 3.3 Sub-collection: `organizations/{orgId}/members`
*The pool of people available to be assigned to roles.*

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Auto-generated ID |
| `name` | String | Full Name |
| `email` | String | Email Address |
| `avatarUrl` | String | Profile Picture URL |
| `status` | String | `'active'`, `'inactive'` |
| `joinedAt` | Timestamp | Date Joined |

---

## 4. Core Algorithms & Logic

### 4.1 Path Enumeration Strategy (The "Speed Layer")
Reason: Firestore cannot easily do recursive queries (e.g., "Get all nodes under Marketing").
Solution: Store the full path on every node.

*   **Format**: `ROOT_ID/PARENT_ID/NODE_ID`
*   **Write Logic**: When creating a node, `path = parent.path + "/" + newNode.id`
*   **Move Logic**: When moving a subtree:
    1.  Get all descendants: `nodes.where("path", "active", oldPathPrefix)`
    2.  For each descendant, replace `oldPathPrefix` with `newPathPrefix`.
    3.  Batch update in Firestore.

### 4.2 Operational Intelligence Aggregation
*   **Goal**: Calculate "Total Budget" for the "Tech Team" (including all sub-teams).
*   **Algorithm**:
    1.  **Input**: `targetNodeId` (e.g., Tech Head)
    2.  **Fetch**: Get all nodes where `path` startsWith `targetNode.path`.
    3.  **Reduce**: `totalBudget = nodes.reduce((sum, n) => sum + (n.metadata.budget || 0), 0)`
    4.  **Output**: `{ totalBudget, totalTasks, avgCompletion }`

### 4.3 Risk Heatmap Logic
*   **Goal**: Color-code nodes based on health.
*   **Thresholds**:
    *   🟢 **Green**: `taskLoad < 80%` AND `vacancies == 0`
    *   🟡 **Yellow**: `taskLoad > 80%` OR `budgetUsage > 90%`
    *   🔴 **Red**: `taskLoad > 100%` OR `criticalVacancy == true`

---

## 5. Frontend Architecture (Next.js)

### 5.1 Directory Structure
```
/src/app/(dashboard)/org-intelligence/
  ├── [orgId]/page.tsx       # Main Entry Point
  ├── _components/
  │   ├── OrgChartCanvas.tsx # React Flow Wrapper
  │   ├── GraphControls.tsx  # Zoom, Fit, Filter
  │   ├── Nodes/
  │   │   ├── RoleNode.tsx   # Card Config
  │   │   ├── DeptNode.tsx   # Group Config
  │   │   └── MetricNode.tsx # "War Room" Node
  │   ├── Panels/
  │   │   ├── NodeInspector.tsx # Edit Details Sidepanel
  │   │   └── Teamsearch.tsx    # Add Member Dialog
  └── _hooks/
      ├── useOrgGraph.ts     # Data Subscription
      ├── useAutoLayout.ts   # Dagre Logic
      └── useIntelligence.ts # Aggregation Logic
```

### 5.2 State Management (Zustand Store)
**`useOrgStore`**
```typescript
interface OrgState {
  nodes: Node[];
  edges: Edge[];
  loading: boolean;
  selectedNodeId: string | null;
  
  // Actions
  setGraph: (nodes, edges) => void; 
  updateNodePos: (id, x, y) => void;
  selectNode: (id) => void;
}
```

---

## 6. Security (Firestore Rules)
*Strict rules are mandatory.*

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Check if user is an admin of the organization
    function isAdmin(orgId) {
      return request.auth.uid in get(/databases/$(database)/documents/organizations/$(orgId)).data.admins;
    }

    match /organizations/{orgId} {
      allow read: if request.auth.uid in resource.data.allowedUsers;
      allow write: if request.auth.uid in resource.data.admins;

      match /nodes/{nodeId} {
        allow read: if request.auth.uid in get(/databases/$(database)/documents/organizations/$(orgId)).data.allowedUsers;
        allow write: if isAdmin(orgId); 
      }
    }
  }
}
```

---

## 7. Implementation Roadmap (Detailed)

### Phase 1: Foundation (Day 1-2)
1.  **Setup**: Initialize Next.js route & Firestore client.
2.  **Schema**: Create dummy data script to populate `organizations` and `nodes`.
3.  **Read Hook**: Implement `useOrgGraph` with `onSnapshot`.
4.  **Security**: Apply Firestore Rules.

### Phase 2: Visualization (Day 3-4)
1.  **Canvas**: Setup `<ReactFlow />` with custom node types.
2.  **Layout**: Implement `useAutoLayout` using `dagre`.
    *   *Config*: `rankdir: 'TB'`, `nodesep: 80`, `ranksep: 100`.
3.  **Nodes**: Create `RoleNode` (Avatar + Label + Status Dot).

### Phase 3: Intelligence (Day 5-6)
1.  **Aggregation**: Implement `useIntelligence` hook (Client-side math).
2.  **Hover Cards**: Show aggregated stats on node hover.
3.  **Heatmap**: Add "Overlay Mode" toggle (Visualizes Risk Colors).

### Phase 4: Interactions (Day 7+)
1.  **Drag & Drop**: Allow reparenting nodes.
    *   *Trigger*: Update `parentId` and **recalculate path** for all children.
2.  **Sidebar**: "Inspector Panel" to edit Node Metadata (Budget/Tasks).
3.  **Undo/Redo**: Integrate `zundo` with Zustand store.

---

> **Final Verification Checklist**:
> - [ ] Does schema include `path`? (Yes)
> - [ ] Is Intelligence logic decoupled from Rendering? (Yes, via Hooks)
> - [ ] Are Security Rules defined? (Yes)
> - [ ] Is Tech Stack standard? (Yes)

**This plan is now LOCKED. Proceed with implementation.**
