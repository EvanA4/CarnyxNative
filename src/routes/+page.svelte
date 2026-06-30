<script lang="ts">
  import { invoke } from "@tauri-apps/api/core";

  async function greet() {
    await invoke('greet', { name: "Evan" });
  }

  let url = $state<string>("")
</script>

<div class="h-full flex flex-col justify-center items-center bg-black">
  <p class="text-white">Hello from Carnyx Native</p>
  <div class="flex w-full justify-center">
    <input
      class="bg-white outline-none px-3 py-2 rounded-l-md w-[50%]"
      type='text'
      bind:value={url}
    >
    <button
      class="bg-green-500 active:bg-green-600 px-3 py-2 text-white rounded-r-md"
      onclick={async () => {
        console.log(`I was pressed: ${url}`);
        greet();
      }}
    >Upload</button>
  </div>
</div>