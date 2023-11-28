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