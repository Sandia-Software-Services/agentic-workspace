---
name: agentic-workspace
description: "Orchestrates agentic tasks, dependency trees, and cognitive memory logs on the remote Agentic Workspace VPS."
---

# Agentic Workspace Orchestrator Skill

Use this skill to orchestrate, track, and synchronize your development tasks against a centralized, stateful **Agentic Workspace database** on the remote VPS at **146.190.58.25**.

Instead of loading heavy, unstable JSON-RPC stdio-over-SSH server configs, this skill guides you to interact directly with the VPS database using highly reliable, lightweight terminal shell commands.

---

## 1. Core Architecture
* **State Engine**: Laravel 13 running on the VPS at `/var/www/workspace-mcp`.
* **Database**: PostgreSQL 16 with the `pgvector` extension.
* **Embeddings**: Azure OpenAI (`text-embedding-3-small` - 1536 dimensions) for cognitive memory index.
* **Completions / Workers**: Fireworks.ai running Gemma 2 9b (`accounts/fireworks/models/gemma-2-9b-it`).
* **Connection**: Silent SSH using the explicit private key `/Users/sandiasoftwareservices/.ssh/id_ed25519`.

---

## 2. Command Reference

### A. Fetch Project Plan & Status Trees
To view the colorized recursive task tree and stats table of any active project (e.g. `beach-math-cafe`), execute:
```bash
ssh -i ~/.ssh/id_ed25519 -q -o StrictHostKeyChecking=no root@146.190.58.25 "cd /var/www/workspace-mcp && php artisan workspace:dashboard <project_id>"
```

### B. Retrieve the Next Actionable Task
To fetch the next pending task that has no outstanding parent or child dependencies:
```bash
ssh -i ~/.ssh/id_ed25519 -q -o StrictHostKeyChecking=no root@146.190.58.25 "cd /var/www/workspace-mcp && php artisan tinker --execute=\"\\\$task = App\\\Models\\\Task::where('project_id', '<project_id>')->where('status', 'pending')->whereNull('parent_id')->first(); echo \\\$task ? \\\$task->id . '|' . \\\$task->description : 'NONE';\""
```

### C. Propose a New Subtask (YAGNI Checked)
To propose a subtask, insert it under `pending_approval` status. This automatically dispatches the `ReviewSubtaskProposal` queue job on the VPS to review it against YAGNI principles via the LLM:
```bash
ssh -i ~/.ssh/id_ed25519 -q -o StrictHostKeyChecking=no root@146.190.58.25 "cd /var/www/workspace-mcp && php artisan tinker --execute=\"App\\\Models\\\Task::create(['project_id' => '<project_id>', 'parent_id' => '<parent_uuid>', 'description' => '<subtask_desc>', 'status' => 'pending_approval']);\""
```

### D. Complete Task & Generate Cognitive Memory
When you finish a task, execute this command on the VPS. It updates the status to `completed`, which automatically triggers the Azure OpenAI embedding generator to index a cognitive memory in the `agent_memories` table:
```bash
ssh -i ~/.ssh/id_ed25519 -q -o StrictHostKeyChecking=no root@146.190.58.25 "cd /var/www/workspace-mcp && php artisan tinker --execute=\"\\\$t = App\\\Models\\\Task::find('<task_uuid>'); \\\$t->status = 'completed'; \\\$t->save(); \\\$m = App\\\Models\\\AgentMemory::create(['project_id' => \\\$t->project_id, 'task_id' => \\\$t->id, 'context_summary' => '<summary_of_accomplished_work>']); echo \\\$m->id;\""
```

### E. Query Memory via pgvector Cosine Similarity
To search previous cognitive memories for relevant context using semantic search:
```bash
ssh -i ~/.ssh/id_ed25519 -q -o StrictHostKeyChecking=no root@146.190.58.25 "cd /var/www/workspace-mcp && php artisan tinker --execute=\"print_r(App\\\Models\\\AgentMemory::scopeCosineSimilarity(null, '<semantic_query_string>')->take(3)->get()->toArray());\""
```

---

## 3. Workflow Loop Integration

When you boot up in a workspace containing this skill:
1. **Identify Project**: Read the workspace context to determine the active project name.
2. **Fetch Task**: Run the `workspace:dashboard` query on the VPS to identify what task you should work on.
3. **Execute locally**: Write code, run tests, and verify locally in the user's workspace.
4. **Mark Completed**: Call the VPS completion query to update status and compile cognitive memory logs.
