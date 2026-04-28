<script>
  import { goto } from '$app/navigation';

  let userName = $state('');
  let password = $state('');

  const btnclick = () => {
    if (userName === 'telemedicin1' && password === 'telemed1234') {
      goto('/home');
    } else {
      alert('Login failed');
    }
  };
</script>

<div class="m-4 flex flex-col gap-4 w-64">
  <input
    class="border rounded p-2"
    bind:value={userName}
    placeholder="Brugernavn"
  />

  <input
    class="border rounded p-2"
    bind:value={password}
    type="password"
    placeholder="Kodeord"
  />

  <button
    class="bg-blue-600 text-white rounded p-2"
    onclick={btnclick}
  >
    Login
  </button>
</div>