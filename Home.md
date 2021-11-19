# Svelte FSM Documentation

## Quick Start

### Install Svelte FSM

```bash
npm install svelte-fsm
```

### Create your first FSM and use it in a Svelte component

```svelte
<script>
  import fsm from 'svelte-fsm';

  const simpleSwitch = fsm('off', {
    off: { toggle: 'on' },
    on: { toggle: 'off' }
  });
</script>

<button value={$simpleSwitch} on:click={simpleSwitch.toggle}>
  {$simpleSwitch}
</button>
```
