<script>
  import { onMount } from 'svelte';

  // Svelte 5 Runes for state management
  let tasks = $state([]);
  let newTaskText = $state('');
  let filter = $state('all'); // 'all' | 'active' | 'completed'

  // Load from local storage cache on mount
  onMount(() => {
    const saved = localStorage.getItem('offline_todos');
    if (saved) {
      try {
        tasks = JSON.parse(saved);
      } catch (e) {
        console.error('Failed to load cached tasks', e);
      }
    }
  });

  // Automatically save to device cache whenever tasks change
  $effect(() => {
    localStorage.setItem('offline_todos', JSON.stringify(tasks));
  });

  // Add task handler
  function addTask(e) {
    e.preventDefault();
    if (!newTaskText.trim()) return;
    
    tasks = [
      { id: Date.now(), text: newTaskText.trim(), completed: false },
      ...tasks
    ];
    newTaskText = '';
  }

  // Toggle task completion
  function toggleTask(id) {
    tasks = tasks.map(t => t.id === id ? { ...t, completed: !t.completed } : t);
  }

  // Delete task
  function deleteTask(id) {
    tasks = tasks.filter(t => t.id !== id);
  }

  // Computed filter logic using Svelte 5 $derived rune
  let filteredTasks = $derived.by(() => {
    if (filter === 'active') return tasks.filter(t => !t.completed);
    if (filter === 'completed') return tasks.filter(t => t.completed);
    return tasks;
  });

  let activeCount = $derived(tasks.filter(t => !t.completed).length);
</script>

<main class="min-h-screen bg-slate-950 text-slate-100 flex flex-col items-center py-6 px-4 font-sans select-none">
  <div class="w-full max-w-md bg-slate-900 border border-slate-800 rounded-2xl shadow-xl p-5 flex flex-col h-[85vh]">
    
    <!-- Header -->
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-xl font-bold tracking-tight text-blue-400">Offline Task Vault 📱</h1>
      <span class="text-xs bg-slate-800 text-slate-400 px-2.5 py-1 rounded-full font-mono">
        {activeCount} remaining
      </span>
    </div>

    <!-- Input Form -->
    <form onsubmit={addTask} class="flex gap-2 mb-4">
      <input 
        type="text" 
        bind:value={newTaskText} 
        placeholder="What needs to be done?" 
        class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:border-blue-500 transition"
      />
      <button 
        type="submit" 
        class="bg-blue-600 hover:bg-blue-500 active:scale-95 text-white px-4 py-2.5 rounded-xl text-sm font-semibold transition shadow-md shadow-blue-600/20">
        Add
      </button>
    </form>

    <!-- Filters -->
    <div class="flex bg-slate-950 p-1 rounded-xl mb-4 border border-slate-800/60 text-xs">
      <button 
        onclick={() => filter = 'all'} 
        class="flex-1 py-1.5 rounded-lg font-medium transition {filter === 'all' ? 'bg-slate-800 text-blue-400 shadow' : 'text-slate-400 hover:text-slate-200'}">
        All
      </button>
      <button 
        onclick={() => filter = 'active'} 
        class="flex-1 py-1.5 rounded-lg font-medium transition {filter === 'active' ? 'bg-slate-800 text-blue-400 shadow' : 'text-slate-400 hover:text-slate-200'}">
        Active
      </button>
      <button 
        onclick={() => filter = 'completed'} 
        class="flex-1 py-1.5 rounded-lg font-medium transition {filter === 'completed' ? 'bg-slate-800 text-blue-400 shadow' : 'text-slate-400 hover:text-slate-200'}">
        Done
      </button>
    </div>

    <!-- Task List Container (Scrollable) -->
    <div class="flex-1 overflow-y-auto space-y-2.5 pr-1 custom-scrollbar">
      {#if filteredTasks.length === 0}
        <div class="h-full flex flex-col items-center justify-center text-slate-500 text-sm space-y-1">
          <p>No tasks found here.</p>
          <p class="text-xs">Your device cache is clean!</p>
        </div>
      {- else}
        {#each filteredTasks as task (task.id)}
          <div class="group flex items-center justify-between bg-slate-950/60 border border-slate-800/80 p-3 rounded-xl hover:border-slate-700 transition">
            
            <div class="flex items-center gap-3 overflow-hidden cursor-pointer flex-1" onclick={() => toggleTask(task.id)}>
              <input 
                type="checkbox" 
                checked={task.completed} 
                onchange={() => toggleTask(task.id)}
                class="w-4 h-4 rounded border-slate-700 text-blue-600 focus:ring-0 cursor-pointer accent-blue-600"
              />
              <span class="text-sm truncate transition {task.completed ? 'line-through text-slate-500' : 'text-slate-200'}">
                {task.text}
              </span>
            </div>

            <button 
              onclick={() => deleteTask(task.id)} 
              class="text-slate-500 hover:text-red-400 p-1.5 rounded-lg transition opacity-60 group-hover:opacity-100">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
              </svg>
            </button>
          </div>
        {/each}
      {/if}
    </div>

    <!-- Footer info -->
    <div class="pt-3 mt-2 border-t border-slate-800/80 text-center text-[10px] text-slate-500 uppercase tracking-wider font-mono">
      Runs 100% Offline via Device Storage Cache
    </div>

  </div>
</main>
