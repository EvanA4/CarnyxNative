<script lang="ts">
  let url = $state<string>("")
</script>

<div class="container">
  <p class="text-red-500">Hello from Carnyx Native</p>
  <input
    type='text'
    bind:value={url}
  >
  <button
    onclick={() => {
      console.log(`I was pressed: ${url}`)
    }}
  >Click me now!</button>
</div>

<style>
.container {
  margin: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: center;
  background-color: black;
}
</style>
