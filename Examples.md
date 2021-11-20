# Simple on/off switch
[View in Svelte REPL](https://svelte.dev/repl/431cef60a5554253b00dfdde2ad096ec)

```javascript
import fsm from 'svelte-fsm';

const simpleSwitch = fsm('off', {
  off: { toggle: 'on'  },
  on:  { toggle: 'off' }
});

simpleSwitch.toggle(); // => 'on'
simpleSwitch.toggle(); // => 'off'
```

Also see a [switch that includes a counter](https://svelte.dev/repl/b43d3c08343e47fcb17c2e47664bbdd2) (demonstrates the `_enter()` action with a side-effect)

# Traffic light using timers
[View in Svelte REPL](https://svelte.dev/repl/779253dd54b542cba1b35036036375be)

```javascript
import fsm from 'svelte-fsm';

const trafficLight = fsm('green', {
  green: {
    _enter() { this.change.debounce(20000); },
    change: 'yellow'
  },

  yellow: {
    _enter() { this.change.debounce(5000); },
    change: 'red'
  },

  red: {
    _enter() { this.change.debounce(20000); },
    change: 'green'
  }
});

trafficLight.subscribe(console.log);

// [ immiadetely  ] => 'green'
// [ after 20 sec ] => 'yellow'
// [ after  5 sec ] => 'red'
// [ after 20 sec ] => 'green'
// ...
```

# Svelte form component
[View in Svelte REPL](https://svelte.dev/repl/cb90cb526f7b4dc98efbc6c67b35dca2)

```svelte
<script>
  import fsm from 'svelte-fsm';

  let value, error;
	
  const form = fsm('entering', {
    entering: {
      submit: 'submitting'
    },

    submitting: {
      _enter() {
        const body = new URLSearchParams({value});
        fetch('https://some.endpoint', { method: 'POST', body })
          .then(this.success)
          .catch(this.error);
      },

      success(response) {
        if (response.status === '200') {
          return 'completed';
        } else {
          error = { code: response.status, message: response.statusText };
          return 'invalid';
        }
      },

      error(err) {
        error = err;
        return 'invalid';
      }
    },

    invalid: {
      input() {
        error = null;
        return 'entering';
      }
    },

    completed: {}
  });

  $: disabled = !['entering', 'invalid'].includes($form);
</script>

<h1>Svelte FSM</h1>
<h2>Form States</h2>

<form on:submit|preventDefault={form.submit}>
  <input bind:value {disabled} required="required" on:input={form.input}>
  <button type="submit" disabled={$form !== 'entering'}>Submit</button>
</form>

{#if $form === 'completed'}
  Data submitted!
{/if}

{#if $form === 'invalid'}
  <div class="error">
    {error.message}
    Modify value and try again.
  </div>
{/if}

<style>
  .error { color: red; }
</style>
```
