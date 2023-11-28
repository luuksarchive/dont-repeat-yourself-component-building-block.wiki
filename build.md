# 🏗️ Build

I don't know how to call this component yet, but for now I'm just calling it List.

Here is an example of how you can import the component.

```svelte
<script>
  import List from '$lib/components/List.svelte';

  export let players = [];
</script>

<List {players} />
```

The plan is to be able to expand the rows with more info about the players. To achieve this I had to make a different component for the row to separately store the open state.

```svelte
<script>
  import { slide } from 'svelte/transition';

  let open = false;
  let toggle = () => (open = !open);
</script>

<tr on:click={toggle}>
  {#if open}
    <td transition:slide={{ duration: 200 }} colspan="6"> Extra verhaal en statstieken. </td>
  {/if}
</tr>
```

