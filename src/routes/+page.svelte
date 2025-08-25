<script>
  import { onMount } from "svelte";
  import initSqlJs from "sql.js";

  let db;
  let name = "";
  let age = "";
  let job = "";
  let city = "";
  let notes = "";
  let users = [];

  // Initialize DB from OPFS or create new
  async function initDb() {
    const SQL = await initSqlJs({
      locateFile: file => `/sql-wasm.wasm` // served from /static
    });

    const root = await navigator.storage.getDirectory();
    const handle = await root.getFileHandle("data.sqlite", { create: true });
    const file = await handle.getFile();
    const buffer = await file.arrayBuffer();

    db = buffer.byteLength > 0
      ? new SQL.Database(new Uint8Array(buffer))
      : new SQL.Database();

    db.run(`
      CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        age TEXT,
        job TEXT,
        city TEXT,
        notes TEXT
      )
    `);

    loadUsers();
  }

  // Save DB to OPFS
  async function saveDb() {
    const root = await navigator.storage.getDirectory();
    const handle = await root.getFileHandle("data.sqlite", { create: true });
    const writable = await handle.createWritable();
    await writable.write(db.export());
    await writable.close();
  }

  // Load all users
  function loadUsers() {
    users = [];
    const stmt = db.prepare("SELECT * FROM users");
    while (stmt.step()) {
      users.push(stmt.getAsObject());
    }
    stmt.free();
  }

  // Handle form submit
  async function submitForm() {
    db.run(
      "INSERT INTO users (name, age, job, city, notes) VALUES (?, ?, ?, ?, ?)",
      [name, age, job, city, notes]
    );
    await saveDb();
    loadUsers();

    // clear form
    name = age = job = city = notes = "";
  }

  onMount(initDb);
</script>

<div class="p-6 max-w-lg mx-auto">
  <h1 class="text-2xl font-bold mb-4">User Form</h1>

  <form on:submit|preventDefault={submitForm} class="grid gap-2 mb-6">
    <input bind:value={name} placeholder="Name" class="border p-2 rounded" />
    <input bind:value={age} placeholder="Age" class="border p-2 rounded" />
    <input bind:value={job} placeholder="Job" class="border p-2 rounded" />
    <input bind:value={city} placeholder="City" class="border p-2 rounded" />
    <input bind:value={notes} placeholder="Notes" class="border p-2 rounded" />
    <button type="submit" class="bg-blue-600 text-white p-2 rounded">Submit</button>
  </form>

  <h2 class="text-xl font-semibold mb-2">Saved Users</h2>
  <table class="w-full border">
    <thead>
      <tr class="bg-gray-100">
        <th class="border p-2">ID</th>
        <th class="border p-2">Name</th>
        <th class="border p-2">Age</th>
        <th class="border p-2">Job</th>
        <th class="border p-2">City</th>
        <th class="border p-2">Notes</th>
      </tr>
    </thead>
    <tbody>
      {#each users as u}
        <tr>
          <td class="border p-2">{u.id}</td>
          <td class="border p-2">{u.name}</td>
          <td class="border p-2">{u.age}</td>
          <td class="border p-2">{u.job}</td>
          <td class="border p-2">{u.city}</td>
          <td class="border p-2">{u.notes}</td>
        </tr>
      {/each}
    </tbody>
  </table>
</div>
