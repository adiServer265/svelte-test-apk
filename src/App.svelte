<script>
  import { onMount } from 'svelte';

  // Svelte 5 State Runes
  let people = $state([]);
  let nameInput = $state('');
  let roleInput = $state('');
  let editingId = $state(null);
  let editName = $state('');
  let editRole = $state('');

  // Fetch all records (GET)
  async function fetchPeople() {
    const res = await fetch('/api/people');
    people = await res.json();
  }

  onMount(fetchPeople);

  // Create record (POST)
  async function handleCreate(e) {
    e.preventDefault();
    if (!nameInput || !roleInput) return;

    await fetch('/api/people', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: nameInput, role: roleInput })
    });

    nameInput = '';
    roleInput = '';
    fetchPeople();
  }

  // Delete record (DELETE)
  async function handleDelete(id) {
    await fetch(`/api/people/${id}`, { method: 'DELETE' });
    fetchPeople();
  }

  // Start editing mode
  function startEdit(person) {
    editingId = person.id;
    editName = person.name;
    editRole = person.role;
  }

  // Save changes (PATCH)
  async function handleUpdate(id) {
    await fetch(`/api/people/${id}`, {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: editName, role: editRole })
    });

    editingId = null;
    fetchPeople();
  }
</script>

<main style="max-width: 600px; margin: 40px auto; font-family: sans-serif; padding: 20px;">
  <h2>Rust Axum + Svelte 5 Manager</h2>

  <!-- Create Form (POST) -->
  <form onsubmit={handleCreate} style="display: flex; gap: 10px; margin-bottom: 20px;">
    <input type="text" placeholder="Name" bind:value={nameInput} style="padding: 8px; flex: 1;" />
    <input type="text" placeholder="Role" bind:value={roleInput} style="padding: 8px; flex: 1;" />
    <button type="submit" style="padding: 8px 16px; background: #2563eb; color: white; border: none; cursor: pointer;">Add Person</button>
  </form>

  <!-- List People -->
  <ul style="list-style: none; padding: 0;">
    {#each people as person (person.id)}
      <li style="background: #f4f4f5; padding: 12px; margin-bottom: 10px; border-radius: 6px; display: flex; justify-content: space-between; align-items: center;">
        
        {#if editingId === person.id}
          <!-- Inline Edit Inputs -->
          <div style="display: flex; gap: 5px; flex: 1; margin-right: 10px;">
            <input type="text" bind:value={editName} style="padding: 4px; flex: 1;" />
            <input type="text" bind:value={editRole} style="padding: 4px; flex: 1;" />
          </div>
          <div>
            <button onclick={() => handleUpdate(person.id)} style="background: #16a34a; color: white; border: none; padding: 6px 10px; cursor: pointer;">Save</button>
            <button onclick={() => editingId = null} style="background: #6b7280; color: white; border: none; padding: 6px 10px; cursor: pointer;">Cancel</button>
          </div>
        {:else}
          <!-- Normal View -->
          <div>
            <strong>{person.name}</strong> <span style="color: #666;">({person.role})</span>
          </div>
          <div style="display: flex; gap: 5px;">
            <button onclick={() => startEdit(person)} style="background: #ca8a04; color: white; border: none; padding: 6px 10px; cursor: pointer;">Edit</button>
            <button onclick={() => handleDelete(person.id)} style="background: #dc2626; color: white; border: none; padding: 6px 10px; cursor: pointer;">Delete</button>
          </div>
        {/if}

      |</li>
    {/each}
  </ul>
</main>
